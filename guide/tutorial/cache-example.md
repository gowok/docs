# Redis Cache

First, you have to [make a project](./project-setup),
you can learn in [Project Setup](./project-setup) section.

## Make Configuration
1. Create file with name `config.yaml`.
2. Put following lines in that file:
```yaml
web:
    enabled: true
    host: :8080

redis:
    default:
        enabled: true
        dsn: redis://localhost:6379/0
```
It means you enabled the web server and the host will be `:8080`.
Redis connection is enabled on `localhost:6379`.

## Make Routes
Put following lines in `main.go` file:
```go
package main

import (
	"context"
	"encoding/json"
	"net/http"

	"github.com/gowok/gowok"
	"github.com/gowok/gowok/web/request"
	"github.com/gowok/gowok/web/response"
	"github.com/gowok/plugins/redis"
)

type CacheInput struct {
	Value string `json:"value"`
}

func ConfigureRoute(_ context.Context) {
	r := gowok.Web

	r.Get("/cache/{key}", func(w http.ResponseWriter, r *http.Request) {
		client := redis.Client().OrPanic()

		value, err := client.Get(r.Context(), r.PathValue("key")).Result()
		if err != nil {
			response.New(w).NotFound(err)
			return
		}

		response.New(w).Ok(CacheInput{Value: value})
	})

	r.Post("/cache/{key}", func(w http.ResponseWriter, r *http.Request) {
		client := redis.Client().OrPanic()

		input := CacheInput{}
		err := request.New(r).JSON(&input)
		if err != nil {
			response.New(w).BadRequest(err)
			return
		}

		err = client.Set(r.Context(), r.PathValue("key"), input.Value, 0).Err()
		if err != nil {
			response.New(w).InternalServerError(err)
			return
		}

		response.New(w).Created()
	})
}

func main() {
	gowok.Configures(
		redis.Configure,
		ConfigureRoute,
	)
	gowok.Run()
}
```

## Install Dependencies
Run this in your terminal:
```bash
go mod tidy
```

## Run
Run this in your terminal:
```bash
go run main.go --config config.yaml
```

It will shows something like this:
```
{"time":"2025-11-20T10:03:05.14919773+07:00","level":"INFO","msg":"starting web"}
```

## Test
Run this in your terminal:
```bash
curl -X POST localhost:8080/cache/greeting \
  -H "Content-Type: application/json" \
  -d '{"value":"hello"}' -v
```

It will shows something like this:
```
< HTTP/1.1 201 Created
```

Then get the value:
```bash
curl localhost:8080/cache/greeting -v
```

It will shows something like this:
```
< HTTP/1.1 200 OK
{"value":"hello"}
```

Your Redis cache is running well, because it response with 200 OK.
