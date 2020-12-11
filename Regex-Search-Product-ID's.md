# Regex Search Product ID's - HTTP POST
Endpoint: **[https://co2.dcronqvist.se/products/search/id/regex](https://co2.dcronqvist.se/products/search/id/regex)**

Example cURL GET:
```shell
$ curl -X POST -d '{ "search": "accumu" }' -H "Content-Type: application/json" 127.0.0.1:5000/products/search/id/regex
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