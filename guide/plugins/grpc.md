# gRPC

Gowok provides gRPC as a plugin.

## Configuration

```yaml
grpc:
  enabled: true
  host: ":9090"
```

## Usage

```go
import "github.com/gowok/plugins/grpc"

// register services with grpc package helpers
```

## Shutdown

Gowok stops the gRPC server automatically on stop. Manual:

```go
grpc.Shutdown()
```
