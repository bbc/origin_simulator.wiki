# Example payload

## Payload

file: example.json

```
{
    "body": "{\"headers\":[],\"statusCode\":200,\"body\":\"hello world!\"}",
    "stages": [
        { "at": 0,    "status": 200, "latency": "4000ms"}
    ]
}
```

## Post the file

```
cat example.json | curl -X POST -d @- http://127.0.0.1:8080/add_recipe
```

## Testing the payload

```
time curl http://127.0.0.1:8080/foo
```