# Project

`gowok.Project` is the object that holds Gowok internals, including registered setup functions and the project runtime.

Configuration is available through the package-level `gowok.Config` pointer. Use `gowok.Config.Map()` to read the raw configuration as `map[string]any`. These values are not fields on `gowok.Project`.
See [Reading configuration](/guide/configuration.html#reading) for details.

## `Configures()`

Use `Configures()` to initialize resources before the project runs. Common tasks include:

* HTTP routing
* GRPC service registration
* event listener setup

The function accepts zero or more `gowok.ConfigureFunc` values. Each `ConfigureFunc` has the signature `func(context.Context)`:

```go
func Configures(configures ...ConfigureFunc) *Project
```

Gowok calls each setup function during configuration, passing the runtime context. It stores the functions on the project and returns `*gowok.Project`, so you can chain `Run()`:

```go
package main

import (
	"context"

	"github.com/gowok/gowok"
)

func ConfigureDB(_ context.Context) {
	// Initialize database resources.
}

func ConfigureRoute(_ context.Context) {
	// Register HTTP routes with gowok.Web.
}

func main() {
	gowok.
		Configures(ConfigureDB, ConfigureRoute).
		Run()
}
```

## `Run()`

`Run()` starts the configured project:

Call the package-level function when you do not need to keep the project:

```go
gowok.Run()
```

Call the method on the `*gowok.Project` returned by `Configures()` when registering setup functions:

```go
project := gowok.Configures(ConfigureDB, ConfigureRoute)
project.Run()
```
