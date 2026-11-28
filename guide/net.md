# Net

Gowok provides a TCP/Unix network listener through `gowok.Net`.

## Configuration

Enable it in `config.yaml`:

```yaml
net:
  enabled: true
  type: tcp
  address: ":9000"
```

Supported listener types:

- `tcp`
- `unix`

## Handling Connections

Register a connection handler before running the project:

```go
gowok.Net.HandleFunc(func(conn net.Conn) {
	defer conn.Close()
	_, _ = conn.Write([]byte("hello\n"))
})
```

## Shutdown

Gowok shuts down the listener automatically when the project stops.
You can also call it manually:

```go
gowok.Net.Shutdown()
```