[TOC levels=1-3]: # "#### Table of Contents"

#### Table of Contents
- [Partial array matching](#partial-array-matching)
- [Fixed vs. Random Array Ordering](#fixed-vs-random-array-ordering)

# Partial array matching

Suppose you have this **actual** JSON

```json
["red", "green", "blue"]
```

and you just want to make sure that the array starts with `"red"`. If
you tested the JSON against this **pattern**:

```json
["red"]
```

the test would fail since the **actual** JSON has more than one entry in
the `$` array and you specified an exact match (see
[[Matching properties and values exactly|Matching-properties-and-values-exactly]]).

To allow zero or more additional array elements use the `"..."` wildcard
element as **last** entry in the array in your **pattern** JSON like
this:

```json
["red", "..."]
```

If you only want to assert that the **actual** JSON is an array and you
don't care about the entries at all you can use a single element array
containing the `"..."` wildcard entry in your **pattern** to match zero
or more elements:

```json
["..."]
```

See also [[Ignoring values|Ignoring-values]].

# Fixed vs. Random Array Ordering

Per default array ordering is fixed. To match any array orders see
[Fixed vs. Random Array Ordering](Matching-properties-and-values-exactly#fixed-vs-random-array-ordering).
