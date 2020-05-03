[TOC levels=1-3]: # "#### Table of Contents"

#### Table of Contents
- [Partial object matching](#partial-object-matching)

# Partial object matching

Suppose you have this **actual** JSON

```json
{
  "id": 12,
  "brand": "BMW",
  "color": "red"
}
```

and you just want to make sure that the object has the properties
`"brand"` and `"color"`.

If you tested the JSON against this **pattern**:

```json
{
  "brand": "BMW",
  "color": "red"
}
```

the test would fail since the **actual** JSON has more than two entry in
the `$` object and you specified an exact match (see
[[Matching properties and values exactly|Matching-properties-and-values-exactly]]).

To allow zero or more additional object properties use the `"..." :
"..."` wildcard property as **last** entry in the object in your
**pattern** JSON like this:

```json
{
  "brand": "BMW",
  "color": "red",
  "..." : "..."
}
```

Note that object property ordering is not fixed. Testing the **actual**
JSON against this **pattern** also succeeds:

```json
{
  "color": "red",
  "brand": "BMW",
  "..." : "..."
}
```

If you only want to assert that the **actual** JSON is an object and you
don't care about the properties at all you can use an object containing
only the `"..." : "..."` wildcard property in your **pattern** to match
zero or more properties:

```json
{
  "..." : "..."
}
```

See also [[Ignoring values|Ignoring-values]].
