# Get all Tags on Products - HTTP GET
Endpoint: **[https://co2.dcronqvist.se/products/tags/all](https://co2.dcronqvist.se/products/tags/all)**

Example cURL POST:
```shell
$ curl 127.0.0.1:5000/products/tags/all
```

## Responses
### 200 OK
```python
{
    "response": [
        "iron",
        "green",
        "wooden",
        ...
    ],
    "status_code": 200,
    "status": "200 OK"
}
```