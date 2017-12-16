For verifying that a JSON looks exactly as you expect, you provide
a pattern that looks just like the JSON document.

Suppose your API sends this **actual** JSON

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

You would test it against this **pattern**:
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

using

```
Majx.assertJsonMatches(pattern, actual);
```

This verifies that
* all attributes and values are present
* all values have the expected types and contents, e.g. `$.engine.cylinders` must be of type `number` and have value `4`.
* the array at `$.features` has exactly 2 elements. The ordering of array elements is fixed. E.g. `$.features[1]` must be `satnav` or the test will fail.
To allow additional entries have a look at [[Partial array matching|Partial-array-matching]].
* the objects `$` (the root object) and `$.engine` may not have additional properties. To allow additional properties have a look at [[Partial object matching|Partial-object-matching]] 

Note, that the ordering of object properties is not fixed. This means that the test would succeed if the **actual** JSON would
start like

```
{
    "color": "red",
    "brand": "BMW",
    ...
}
``` 