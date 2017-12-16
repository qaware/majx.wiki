Suppose you have this **actual** JSON

```json
{
  "id": 12,
  "url": "https://my-cardealer.com/cars/12",
  "lastUpdated": "2017-12-16T13:08:44+00:00",
  "brand": "BMW",
  "color": "red",
  "engine": {
    "cylinders": 4,
    "gearbox": "automatic"
  },
  "features": [
    "air con",
    "satnav"
  ]
}
```

and you just want to make sure that the car has the feature `"air con"` (in the `$.features` array). 
If you tested the JSON against this **pattern**:

```json
{
  "id": 12,
  "url": "https://my-cardealer.com/cars/12",
  "lastUpdated": "2017-12-16T13:08:44+00:00",
  "brand": "BMW",
  "color": "red",
  "engine": {
    "cylinders": 4,
    "gearbox": "automatic"
  },
  "features": [
    "air con"
  ]
}
```

the test would fail since the **actual** JSON has more than one entry in the `$.features` array and you specified an 
exact match (see [[Matching properties and values exactly|Matching-properties-and-values-exactly]]).

To allow zero or more additional array elements use the `"..."` wildcard element as **last** entry
in the array in your **pattern** JSON like this:

```json
{
  "id": 12,
  "url": "https://my-cardealer.com/cars/12",
  "lastUpdated": "2017-12-16T13:08:44+00:00",
  "brand": "BMW",
  "color": "red",
  "engine": {
    "cylinders": 4,
    "gearbox": "automatic"
  },
  "features": [
    "air con",
    "..."
  ]
}
```

If you only want to assert that there is a features array and you don't care about the entries 
at all you can use this **pattern**:

```json
{
  "id": 12,
  "url": "https://my-cardealer.com/cars/12",
  "lastUpdated": "2017-12-16T13:08:44+00:00",
  "brand": "BMW",
  "color": "red",
  "engine": {
    "cylinders": 4,
    "gearbox": "automatic"
  },
  "features": [
    "..."
  ]
}
``` 
See also [[Ignoring values|Ignoring-values]].

# Fixed Array Ordering
Please note that the test fails if the `"air con"` element is not the first array element in the **actual** JSON 
since array ordering is fixed. This **actual** JSON would not match the pattern and cause an `AssertionError`:

```json
{
  "id": 12,
  "url": "https://my-cardealer.com/cars/12",
  "lastUpdated": "2017-12-16T13:08:44+00:00",
  "brand": "BMW",
  "color": "red",
  "engine": {
    "cylinders": 4,
    "gearbox": "automatic"
  },
  "features": [
    "satnav",
    "air con"
  ]
}
```

The output would look like:
```
java.lang.AssertionError: Error at location $.features[0]: Value does not match
Expected: is "air con"
     but: was "satnav".

--------------------------------------------------------------------------------------------
Actual JSON
--------------------------------------------------------------------------------------------
{
  "id" : 12,
  "url" : "https://my-cardealer.com/cars/12",
  "lastUpdated" : "2017-12-16T13:08:44+00:00",
  "brand" : "BMW",
  "color" : "red",
  "engine" : {
    "cylinders" : 4,
    "gearbox" : "automatic"
  },
  "features" : [ "satnav", "air con" ]
}

--------------------------------------------------------------------------------------------
Pattern
--------------------------------------------------------------------------------------------
{
  "id" : 12,
  "url" : "https://my-cardealer.com/cars/12",
  "lastUpdated" : "2017-12-16T13:08:44+00:00",
  "brand" : "BMW",
  "color" : "red",
  "engine" : {
    "cylinders" : 4,
    "gearbox" : "automatic"
  },
  "features" : [ "air con", "..." ]
}
```
Random array ordering is not supported at the moment.