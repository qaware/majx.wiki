Suppose you have this **actual** JSON

```json
["red", "green", "blue"]
```

and you just want to make sure that the array starts with `"red"`. 
If you tested the JSON against this **pattern**:

```json
["red"]
```

the test would fail since the **actual** JSON has more than one entry in the `$` array and you 
specified an exact match 
(see [[Matching properties and values exactly|Matching-properties-and-values-exactly]]).

To allow zero or more additional array elements use the `"..."` wildcard element as **last** entry
in the array in your **pattern** JSON like this:

```json
["red", "..."]
```

If you only want to assert that the **actual** JSON is an array and you don't care about the entries 
at all you can use a single element array containing the `"..."` wildcard entry in your **pattern**
to match zero or more elements:

```json
["..."]
```
 
See also [[Ignoring values|Ignoring-values]].

# Fixed Array Ordering

Please note that the test fails if the `"red"` element is not the first array element in 
the **actual** JSON since array ordering is fixed. This **actual** JSON would not match 
the pattern and cause an `AssertionError`:

```json
[ "green", "blue", "red" ]
```

The output would look like:
```
java.lang.AssertionError: Error at location $[0]: Value does not match
Expected: is "red"
     but: was "green".

--------------------------------------------------------------------------------------------
Actual JSON
--------------------------------------------------------------------------------------------
[ "green", "blue", "red" ]

--------------------------------------------------------------------------------------------
Pattern
--------------------------------------------------------------------------------------------
[ "red", "..." ]

```
Random array ordering is not supported at the moment.