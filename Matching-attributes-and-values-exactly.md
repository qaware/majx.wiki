This **pattern**
```
{
  "expected" : "to be here"
}
```

is matched by this **actual** JSON

```
{
  "expected" : "to be here"
}
```

... but not by this one

```
{}
```

The test

```
Majx.assertJsonMatches(pattern, actual);
```
results in an ``AssertionError``
```
Error at location $: Size of object properties does not match.
Expected properties:       expected
Actual properties:         (empty)
Not matched properties:    expected
Expected: <1>
     but: was <0>.

--------------------------------------------------------------------------------------------
Actual JSON
--------------------------------------------------------------------------------------------
{ }

--------------------------------------------------------------------------------------------
Pattern
--------------------------------------------------------------------------------------------
{
  "expected" : "to be here"
}
```

This **actual** JSON does not match either because it has unexpected properties that are not declared
in the pattern:

```JSON
{
  "expected" : "to be here",
  "i" : "am unexpected"
}
```
Error:
```
Error at location $: Size of object properties does not match.
Expected properties:       expected
Actual properties:         expected, i
Not matched properties:    i
Expected: <1>
     but: was <2>.
     
... (actual and pattern JSONs omitted)
```