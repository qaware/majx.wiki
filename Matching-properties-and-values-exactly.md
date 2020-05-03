[TOC levels=1-3]: # "#### Table of Contents"

#### Table of Contents
- [Matching properties and values exactly](#matching-properties-and-values-exactly)
- [Assertion Error Output](#assertion-error-output)
- [Fixed vs. Random Array Ordering](#fixed-vs-random-array-ordering)

# Matching properties and values exactly

To verify that an **actual** JSON looks exactly as you expect, you
provide a **pattern** that looks just like the JSON document.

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
  * the objects `$` (the root object) and `$.engine` may not have
    additional properties. To allow additional properties have a look at
    [[Partial object matching|Partial-object-matching]].
  * the array at `$.features` must have exactly 2 elements. The ordering
    of array elements is fixed. E.g. `$.features[1]` must be `"satnav"`
    or the test will fail. To allow additional entries have a look at
    [[Partial array matching|Partial-array-matching]]. To provide
    expected values programmatically have a look at
    [[Programmatic expectations|Programmatic-expectations]].
* all values have the expected types and contents
  * e.g. `$.engine.cylinders` must be of type `number` and have value
    `4`. If you just want to make sure that the property is there and
    don't care about type and content of values see
    [[Ignoring values|Ignoring-values]].

Note, that the ordering of object properties is not fixed (as opposed to
arrays). This means that the test would succeed if the **actual** JSON
would start like

```
{
    "color": "red",
    "brand": "BMW",
    ...
}
```

# Assertion Error Output

If the **actual** JSON does not match the pattern, e.g. if the property
`$.engine.fuelType` has value `"diesel"` instead of the expected `"gas"`
the output looks like:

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

# Fixed vs. Random Array Ordering

Lets have a closer look at the array at location `$.features`.

Per default array ordering is fixed. The test fails if the `"air con"`
element is not the first array element in the **actual** JSON:

```json
[ "satnav", "air con" ]
```

The output would look like:

```
java.lang.AssertionError: Error at location $.features[0]: Value does not match
Expected: is "air con"
     but: was "satnav".
(...)
```

To ignore array ordering use the `assertJsonMatchesAnyArrayOrder`  
methods on `Majx` or the `matchesJsonAnyArrayOrder` hamcrest matcher.

```
import static de.qaware.majx.Majx.assertJsonMatchesAnyArrayOrder;
import static de.qaware.majx.hamcrest.IsMatchingJsonAnyArrayOrder.matchesJsonAnyArrayOrder;

assertJsonMatchesAnyArrayOrder(pattern, actual);
assertThat(actual, matchesJsonAnyArrayOrder(pattern);
```

Note, that this methods will ignore array ordering for *all* arrays
contained in the actual json. If only a subset of arrays should be
matched in any order use a combination of the methods using wildcards:

The **actual** JSON is:

```json
{
  "fixed" : ["this", "should", "be", "fixed"],
  "random": ["is", "any", "order", "ok"]
}
```

First test using `assertJsonMatches` matching the fixed arrays  
only with **pattern** JSON:

```json
{
  "fixed": ["this", "should", "be", "fixed"],
  "random": ["..."]
}
```

Second test using `assertJsonMatchesAnyArrayOrder` matching the random
arrays  
only with **pattern** JSON:

```json
{
  "fixed": ["..."],
  "random": ["any", "order", "is", "ok"]
}
```

