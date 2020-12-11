# Get all Product ID's - HTTP GET
Endpoint: **[https://co2.dcronqvist.se/products/id/all](https://co2.dcronqvist.se/products/id/all)**

Example cURL GET:
```shell
$ curl 127.0.0.1:5000/products/id/all
```

## Responses
### 200 OK
```python
{
    "response": [
        "accumulator",
        "accumulator-big",
        ...
    ],
    "status_code": 200,
    "status": "200 OK"
}
```