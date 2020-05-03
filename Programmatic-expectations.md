[TOC levels=1-3]: # "#### Table of Contents"

#### Table of Contents
- [Introduction](#introduction)
- [Writing the pattern](#writing-the-pattern)
- [Creating the Mustache Scope](#creating-the-mustache-scope)
  - [Example for `Map<String,String>`](#example-for-mapstringstring)
  - [Example for POJO](#example-for-pojo)
- [Missing placeholder value](#missing-placeholder-value)

# Introduction

Suppose you wish to verify this **actual** JSON:

```json
{
  "id": 12,
  "url": "https://my-cardealer.com/cars/12"
}
```

You fetch the data from your web service, that is running in multiple
environments. You want to be able to run your test against any environment.

* LOCAL: `http:localhost:8765/`
* INT: `https://int.my-cardealer.com/`
* PROD: `https://my-cardealer.com/`

To be able to reuse the same **pattern** file for verifying the data that is 
coming from different environments you
can provide the protocol and host part of the URL programmatically when
invoking the test.

You do this via Mustache Expressions inside the **pattern** and a Mustache
Scope that is passed to Majx when invoking the test.

# Writing the pattern

The **pattern** may look like this:

```json
{
  "id": 12,
  "url": "{{protocol}}://{{host}}/cars/12"
}
```

Majx tries to resolve the two placeholders `protocol` and `host` at runtime
by looking them up in a given Mustache Scope.
 
 
# Creating the Mustache Scope

You can pass the values for the placeholders specified in the **pattern** as
`Map<String,String>` or POJO.

## Example for `Map<String,String>`

Create a map and fill it with mappings for the placeholders.

```
Map<String, String> mustacheScope = new HashMap<>();

mustacheScope.put("protocol", "https");
mustacheScope.put("host", "my-cardealer.com");
```

Pass the map as third argument in `Majx#assertJsonMatches()`.
```
Majx.assertJsonMatches(pattern, actual, mustacheScope);
```

## Example for POJO

Write a POJO that defines your mustache scope. Provide public getters for every placeholder that majx
should be able to resolve. Make sure to use standard naming conventions for getters, 
e.g. `get<<PascalCasedPropertyName>>()`.

```java
private static class MustacheScopePojo {
    private final String protocol;
    private final String host;

    MustacheScopePojo(String protocol, String host) {
        this.protocol = protocol;
        this.host = host;
    }

    public String getProtocol() {
        return protocol;
    }

    public String getHost() {
        return host;
    }
}
```

In your test, just create an instance of `MustacheScopePojo` and pass it as third argument
to `Majx#assertJsonMatches()`.

```
MustacheScopePojo mustacheScope = new MustacheScopePojo("https", "my-cardealer.com");
Majx.assertJsonMatches(pattern, actual, mustacheScope);
```

# Missing placeholder value

If majx cannot resolve one or more placeholders an `AssertionError` is thrown.

Example for missing value for placeholder `host`:

```
java.lang.AssertionError: Error at location $.url: Value does not match. Pattern was evaluated as mustache expression. Original pattern: {{protocol}}://{{host}}/cars/12
Expected: is "https:///cars/12"
     but: was "https://my-cardealer.com/cars/12".

--------------------------------------------------------------------------------------------
Actual JSON
--------------------------------------------------------------------------------------------
{
  "id" : 12,
  "url" : "https://my-cardealer.com/cars/12"
}

--------------------------------------------------------------------------------------------
Pattern
--------------------------------------------------------------------------------------------
{
  "id" : 12,
  "url" : "{{protocol}}://{{host}}/cars/12"
}

--------------------------------------------------------------------------------------------
Mustache Scope
--------------------------------------------------------------------------------------------
protocol = https
```


