# Products
The following page has documentation for all available product endpoints. Quick navigation right here below:
* [Create Product](https://github.com/dcronqvist/co2tracker/wiki/Endpoints-for-Products#create-product---http-post)


# Create Product - HTTP POST
Endpoint: **[https://co2.dcronqvist.se/products/create](https://co2.dcronqvist.se/products/create)**

## Expected payload format (EPF)
The following rules are applied to all keys in the payload using the EPF as a sample:
1. Keys with arrays of specified types specify which types that are allowed for that specific key.
2. Keys with specific values only allow that specific value in the payload.
3. Keys that contain objects are recursively checked using rule 1 and 2.
```python
{
    "_id": ["str"], # e.g. "IKEA-BILLY-5"
    "type": "product", # will always be product
    "tags": ["list"], # e.g. ["furniture", "shelf", "wood"]
    "type_description": ["str"], # "Assembly"
    "prod_name": ["str"], # e.g. "Billy Shelf"
    "weight": ["float", "int"], # e.g. 12.81
    "benchmark": {
        "self_impact": {
            "co2": ["float", "int"], # e.g. 292.62
            "measurement_error": ["float"], # e.g. 0.05 -> 5% error margin
            "energy_sources": ["list"] # e.g. ["Solar", "Nuclear", "Wind"]
        },
        "date": ["str"], # e.g. "2020-11-30-22:50:51"
        "sub_products": ["list"], # should be a list of objects with "product" and "transport" keys
    }
}
```
## Responses

### 200 OK
On successfully creating a new product, you will be met with the exact same object as you requested, together with a `200 OK`.
```python
{
    "response": {
        "_id": ["str"], # e.g. "IKEA-BILLY-5"
        "type": "product", # will always be product
        "tags": ["list"], # e.g. ["furniture", "shelf", "wood"]
        "type_description": ["str"], # "Assembly"
        "prod_name": ["str"], # e.g. "Billy Shelf"
        "weight": ["float", "int"], # e.g. 12.81
        "benchmark": {
            "self_impact": {
                "co2": ["float", "int"], # e.g. 292.62
                "measurement_error": ["float"], # e.g. 0.05 -> 5% error margin
                "energy_sources": ["list"] # e.g. ["Solar", "Nuclear", "Wind"]
            },
            "date": ["str"], # e.g. "2020-11-30-22:50:51"
            "sub_products": ["list"], # should be a list of objects with "product" and "transport" keys
        }
    },
    "status_code": 200,
    "status": "200 OK"
}
```
### 400 Bad Request
If you receive a `400 BAD REQUEST`, you either have missed a key or have specified a disallowed type for a specific key.
```python
{
    "response": "ERROR: Missing key '_id'",
    "status_code": 400,
    "status": "400 BAD REQUEST"
}
```
### 405 Method Not Allowed
If you receive a `405 METHOD NOT ALLOWED`, you are trying to access this POST endpoint by using some other HTTP method than POST.
```python
{
    "response": null, 
    "status": "405 METHOD NOT ALLOWED", 
    "status_code": 405
}
```
# Search Product by Tags - HTTP POST
Endpoint: **[https://co2.dcronqvist.se/products/search/tags](https://co2.dcronqvist.se/products/search/tags)**

## Expected payload format (EPF)
The following rules are applied to all keys in the payload using the EPF as a sample:
1. Keys with arrays of specified types specify which types that are allowed for that specific key.
2. Keys with specific values only allow that specific value in the payload.
3. Keys that contain objects are recursively checked using rule 1 and 2.
```python
{
    "tags": ["list"],
}
```
## Responses
### 200 OK
On successfully specifying an array of tags which are of type `str`, you will be met with a response of the following format. The field `response` will contain an array of all the products that have **all** of the specified tags in the payload.
```python
{
    "response": [ {
        "_id": ["str"], # e.g. "IKEA-BILLY-5"
        "type": "product", # will always be product
        "tags": ["list"], # e.g. ["furniture", "shelf", "wood"]
        "type_description": ["str"], # "Assembly"
        "prod_name": ["str"], # e.g. "Billy Shelf"
    }],
    "status_code": 200,
    "status": "200 OK"
}
```
### 404 Not Found
If there are no products that have **all** of the tags specified in the payload, you will receive a `404 NOT FOUND` error.
```python
{
    "response": "No products found.",
    "status_code": 404,
    "status": "404 NOT FOUND"
}
```
### 400 Bad Request
If you receive a `400 BAD REQUEST`, you are either missing the field `tags` or you have not specified the field `tags` to be an array of strings.
```python
{
    "response": "ERROR: On key 'tags', expected 'str', got 'int'.",
    "status_code": 404,
    "status": "404 NOT FOUND"
}
```