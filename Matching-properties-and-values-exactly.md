To verify that an **actual** JSON looks exactly as you expect, you provide
a **pattern** that looks just like the JSON document.

Suppose you would like to verify this **actual** JSON

```json
{
  "id": 12,
  "url": "https://my-cardealer.com/cars/12",
  "lastUpdated": "2017-12-16T13:08:44+00:00",
  "brand": "BMW",
  "color": "red",
  "engine": {
    "cylinders": 4,
    "fuelType": "gas"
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
    "fuelType": "gas"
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

Majx verifies that
* all attributes and values are present
    * the objects `$` (the root object) and `$.engine` may not have additional properties. To allow additional 
    properties have a look at [[Partial object matching|Partial-object-matching]].
    * the array at `$.features` must have exactly 2 elements. The ordering of array elements is fixed. 
    E.g. `$.features[1]` must be `"satnav"` or the test will fail.
    To allow additional entries have a look at [[Partial array matching|Partial-array-matching]]. To 
    provide expected values programmatically have a look at [[Programmatic expectations|Programmatic-expectations]].
* all values have the expected types and contents
    * e.g. `$.engine.cylinders` must be of type `number` and have value `4`. If you just want to make sure that the property 
    is there and don't care about type and content of values see [[Ignoring values|Ignoring-values]].

Note, that the ordering of object properties is not fixed (as opposed to arrays). This means that the test 
would succeed if the **actual** JSON would start like

```
{
    "color": "red",
    "brand": "BMW",
    ...
}
```

# Assertion Error Output

If the **actual** JSON does not match the pattern, e.g. if the property `$.engine.fuelType` has value 
`"diesel"` instead of the expected `"gas"` the output looks like:

```
java.lang.AssertionError: Error at location $.engine.fuelType: Value does not match
Expected: is "gas"
     but: was "diesel".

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
    "fuelType" : "diesel"
  },
  "features" : [ "air con", "satnav" ]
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
    "fuelType" : "gas"
  },
  "features" : [ "air con", "satnav" ]
}
```