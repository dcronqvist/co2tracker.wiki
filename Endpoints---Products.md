# Products

## Create Product - HTTP POST
Endpoint: **[https://co2.dcronqvist.se/products/create](https://co2.dcronqvist.se/products/create)**

### Expected payload format (EPF)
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
### Responses

#### Success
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
