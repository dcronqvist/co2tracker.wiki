# The data structure
The idea is to have the system behave like a tree where we have nodes and paths 

![image of tree](https://pomf.davebay.net/files/abcq82gh.PNG)

## Objects

### Product

```
{ 
    _id: ObjectID
    type: product
    tags: [STRING]
    type_description: STRING
    impact: { 
        co2: FLOAT
        measurement_error: FLOAT
        energy_sources: [STRING]
    }
    prod_name: STRING
    prod_id: STRING
    weight: FLOAT
    benchmarks: {
        date: {
            ObjectID product: ObjectID transport
        },,,
    }
}
```
#### Keys and Values
__id_ - Globally unique ID for MongoDB  
_type_ - product or transport  
_tags_ - tags are strings that explain what kind of product it is.
_type_description_ - description of what type of product. Is this a refinement of oil? Is it an assembly of a bed?  
_impact.co2_ - kg of co2 emission when this specific part of the chain was processed  
_impact.measurement_error_ - percentage of how accurate the co2 data is  
_impact.energy_sources_ - an array of all the used energy sources used during this step  
_prod_name_ - Humanly readable name of the product  
_prod_id_ - unique id for this product from a specific company  
_weight_ - weight in kg for this product  
_benchmarks_ - all dependencies of this product, and how they were transported to this part of the chain.  
_benchmarks.date_ - which date this dependency is valid from, allows for historical data to be preserved during updates in the tree



### Transport

```
{
    _id: ObjectID
    type: transport
    type_description: STRING (plane, boat, voi, etc.)
    impact: {
        co2: FLOAT (self co2)
        measurement_error: FLOAT (%)
        distance_travelled: FLOAT (in km)
        energy_sources: [STRING] (biofuel, electricity...)
    }
    actual_weight: NUMBER (kg)
    start_lat: LATITUDE
    start_lon: LONGITUDE
    end_lat: LATITUDE 
    end_lon: LONGITUDE
}
```

#### Keys and Values
__id_ - Globally unique ID for MongoDB  
_type_ - product or transport  
_type_description_ - description of what type of product. Is this a refinement of oil? Is it an assembly of a bed?  
_impact.co2_ - kg of co2 emission when this specific part of the chain was processed  
_impact.measurement_error_ - percentage of how accurate the co2 data is  
_impact.distance_travelled_ - kilometers travelled using this transport option  
_impact.energy_sources_ - array or different energy sources that were used for this transport  
_start_lat_ - lat coordinate for where the transport begins  
_start_lon_ - lon coordinate for where the transport begins  
_end_lat_ - lat coordinate for where the transport ends    
_end_lon_ - lon coordinate for where the transport ends  