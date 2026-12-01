[![Go Report Card](https://goreportcard.com/badge/github.com/krakend/krakend-cors)](https://goreportcard.com/report/github.com/krakend/krakend-cors)  [![Go Reference](https://pkg.go.dev/badge/github.com/krakend/krakend-cors/v3.svg)](https://pkg.go.dev/github.com/krakend/krakend-cors/v3)

KrakenD CORS
====

CORS support for [KrakenD](https://www.krakend.io) and the [Lura Project](https://luraproject.org/). See the [documentation](https://www.krakend.io/docs/service-settings/cors/).

## Available flavours

1. [mux](mux) Mux based handlers
2. [gin](gin) Gin based handlers

Check the tests and the documentation for more details

## Configuration

You need to add an ExtraConfig section to the configuration to enable the CORS middleware.
At least one option should be defined.

- `allow_origins` list of strings (you can also use a wildcard, leaving it empty allows all origins too)
- `allow_headers` list of strings
- `allow_methods` list of strings
- `expose_headers` list of strings
- `allow_credentials` bool
- `max_age` duration (Ex: "12h", "5m", "3600s", ...)

### Configuration Example

```
  "extra_config": {
    "security/cors": {
      "allow_origins": [ "http://foobar.com" ],
      "allow_methods": [ "POST", "GET"],
      "max_age": "12h"
    }
  }
  ```

  or leave the defaults (the defaults allows all origins):
  ```
  "extra_config": {
    "security/cors": {
      "allow_origins": []
    }
  }
  ```
