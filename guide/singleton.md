# Singleton
An object container that holds single data type value.
It use get or create mechanism.
For that you need to pass creation function to the singleton constructor.

You can read the singleton value anytime.
If the value exists, it will be returned.
But, if not, creation function will be called.

## New
Create new singleton is easy.
You should import the package.
Then you can start doing that.

When you create new singleton, the creation function not called yet.
It will be called when you doing get for first time.
In other words, you can call it lazy-loaded.

```go
import "github.com/gowok/gowok/singleton"

// New returns a getter/setter with type func(...T) *T.
var YourVar = singleton.New(func() YourType {
    return YourData
})
```

Example:
```go
var client = singleton.New(func() http.Client {
	return http.Client{}
})
```

## Getter/Setter
Retrieving value that held by singleton is easy.
Just call the function returned by `singleton.New`.

```go
func YourVar(...YourType) *YourType
```

Calling `YourVar()` returns `*YourType`.

You can also pass a new value as parameter.
If you do this, singleton will replace old value with the new one.
The setter call returns `*YourType` too.

> Keep in mind, this is getter and setter in single gate.

Example:
```go
res, err := client().Get("https://api.example.com")
if err != nil {
    panic(err)
}
...
```

