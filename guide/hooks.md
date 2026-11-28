# Hooks

Gowok exposes lifecycle hooks through the package-level `gowok.Hooks` object. Use them to run code at specific points in configuration, startup, and graceful shutdown.

Register hooks before the first call to `gowok.Configures()` or `gowok.Run()`. Either call can begin configuration immediately.

## Hook stages

| Stage | When it runs |
| --- | --- |
| `Init` | During configuration, after logger and flag setup but before the configuration file is loaded. |
| `OnStarting` | When the runtime starts, before enabled Web and Net services run. |
| `OnStarted` | After the enabled `Web.run()` and `Net.run()` calls return. This is not a readiness signal. |
| `OnStopped` | Only during a graceful stop in `Forever` mode, after Web and Net have been stopped. |

## API

`gowok.Hooks` exposes one setter and one getter for each stage:

| Stage | Setter signature | Getter signature |
| --- | --- | --- |
| Init | `SetInit(func())` | `Init() func()` |
| Starting | `SetOnStarting(func())` | `OnStarting() func()` |
| Started | `SetOnStarted(func())` | `OnStarted() func()` |
| Stopped | `SetOnStopped(func())` | `OnStopped() func()` |

Each stage holds one callback. Calling its setter again replaces the previous callback; setters do not append. Passing `nil` clears the callback. If a callback is unset or `nil`, its getter returns a no-op `func()`.

Callbacks are synchronous `func()` values. They receive no arguments, including no `context.Context`, and return no value or error. Gowok does not recover panics from hooks.

A getter returns the callback; it does not invoke it. Use the getter's result as a function with the `Getter()()` form:

```go
gowok.Hooks.SetInit(func() {
	// Initialize early resources.
})

// The first call returns the callback; the second call invokes it.
gowok.Hooks.Init()()
```

The same invocation pattern applies to `OnStarting()()`, `OnStarted()()`, and `OnStopped()()`.

## Lifecycle

The normal startup sequence is:

1. Register hooks in `main()` before configuration begins.
2. Gowok sets up the logger and flags, then invokes `Init`.
3. Gowok loads the configuration and creates the final runtime.
4. Gowok configures SQL, Web, and Net.
5. Optional `gowok.Configures(...)` callbacks run with the runtime context.
6. The runtime invokes `OnStarting`, runs enabled services in order (`Web.run()`, then `Net.run()`), and invokes `OnStarted` after they return.

```text
register hooks
  -> Init
  -> load config
  -> create runtime
  -> configure SQL / Web / Net
  -> Configures callbacks
  -> OnStarting
  -> Web.run() / Net.run() when enabled
  -> OnStarted
```

In `Forever` mode, `SIGINT`, `SIGTERM`, or `gowok.Shutdown()` starts this graceful-stop sequence:

```text
cancel runtime context
  -> stop Web
  -> stop Net
  -> OnStopped
  -> os.Exit(0)
```

Context cancellation happens before services stop and before `OnStopped` runs.

::: warning `OnStarted` is not readiness
`Web.run()` and `Net.run()` normally block while their services run. Therefore, `OnStarted` means the enabled run calls returned; it does not mean the services are ready or still running. During graceful exit it can race with shutdown or be skipped entirely because the process exits without waiting for the run goroutine.
:::

::: warning `OnStopped` is only a graceful-stop hook
Ordinary non-`Forever` completion cancels the runtime context when `Run` returns, but does not stop services through the graceful-stop path and does not invoke `OnStopped`. Do not use `OnStopped` as a general completion hook.
:::

## Runtime context

Hooks themselves receive no context. Capture the runtime context from a `gowok.Configures` callback when later hooks or background work need it:

```go
gowok.Configures(func(ctx context.Context) {
	runtimeCtx = ctx
})
```

The runtime context is created with `context.WithCancel(context.Background())`. It has no deadline. Graceful shutdown cancels it before stopping services, so a captured context has `context.Canceled` when inspected inside `OnStopped`.

`Init` runs before the final runtime context exists. Do not depend on a context captured by `Configures` inside `Init`.

## Example

Register every hook before `Configures` and `Run`:

```go
package main

import (
	"context"
	"log/slog"

	"github.com/gowok/gowok"
)

var runtimeCtx context.Context

func main() {
	gowok.Hooks.SetInit(func() {
		slog.Info("init")
	})

	gowok.Hooks.SetOnStarting(func() {
		slog.Info("starting")
	})

	gowok.Hooks.SetOnStarted(func() {
		slog.Info("service run calls returned")
	})

	gowok.Hooks.SetOnStopped(func() {
		slog.Info("stopped", "context_error", runtimeCtx.Err())
	})

	gowok.Configures(func(ctx context.Context) {
		runtimeCtx = ctx
	})

	gowok.Run()
}
```

## Pitfalls

- **Late registration:** A setter called after its stage has passed does not replay that stage. In particular, `Configures()` can trigger `Init`, so register hooks before calling it.
- **Replacement:** A second setter for the same stage replaces the first callback. Compose multiple actions inside one callback or register them from one shared function.
- **Blocking:** Hooks run synchronously. A blocking hook delays the lifecycle stage that invoked it; a blocking `OnStopped` also delays `os.Exit(0)`. Start and manage background work explicitly, and keep shutdown work bounded.
- **Panics:** There is no panic recovery around hooks. A panic can terminate the process instead of returning an error to the caller.
- **Failed configuration after `Init`:** `Init` has already run if configuration loading later fails. Gowok does not roll it back, and later hooks do not run. Avoid irreversible setup in `Init` or account for partial initialization.
- **Repeated `Run` calls:** Each call adds another runtime run function. Hooks can run again, and a non-`Forever` runtime context is already canceled after its first run. Treat a project as a single-run lifecycle rather than a reusable runner.
- **`os.Exit` prevents defers:** The `Forever` graceful-stop path calls `os.Exit(0)` after `OnStopped`. Deferred functions in `main` or in hooks do not run on that path. Put required cleanup in `OnStopped` and ensure it completes synchronously.
