[TOC levels=1-3]: # "#### Table of Contents"

#### Table of Contents
- [Ignoring values](#ignoring-values)

# Ignoring values

Suppose you have this **actual** JSON

```json
{
  "id": 12,
  "lastUpdated": "2017-12-16T13:08:44+00:00",
  "brand": "BMW",
  "color": "red"
}
```

You wish to verify that all properties are present. But you don't want
your tests to break when the data is updated and the `$.lastUpdated`
timestamp changes.

To ignore a single value use the `"..."` wildcard value in your
**pattern**:

```json
{
  "id": 12,
  "lastUpdated": "...",
  "brand": "BMW",
  "color": "red"
}
```

Considerations:

* Although the type of the wildcard value `"..."` is string, any type is
  matched. E.g. the type of property `$.lastUpdated` could change to
  `object` in **actual** JSON and this test would not fail.
* The `"..."` wildcard value also matches value `null`.

To ignore multiple properties in objects have a look at
[[Partial object matching|Partial-object-matching]]. To ignore multiple
elements in arrays have a look at
[[Partial array matching|Partial-array-matching]]. To provide expected
values programmatically have a look at
[[Programmatic expectations|Programmatic-expectations]].
