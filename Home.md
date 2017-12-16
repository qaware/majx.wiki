[[https://github.com/qaware/majx/blob/master/doc/majx-logo-medium.png|alt=majx Logo]]
## Matching JSON expressively
[![Build Status](https://travis-ci.org/qaware/majx.svg?branch=master)](https://travis-ci.org/qaware/majx) [![Coverage Status](https://coveralls.io/repos/github/qaware/majx/badge.svg?branch=master)](https://coveralls.io/github/qaware/majx?branch=master) [![License](http://img.shields.io/badge/license-MIT-green.svg?style=flat)]() [![Download](https://api.bintray.com/packages/qaware-oss/maven/majx/images/download.svg) ](https://bintray.com/qaware-oss/maven/majx/_latestVersion)

Majx is a test library that helps to verify that a JSON document fulfils your expectations regarding
structure and values.

You provide two JSON documents

1. The **pattern** JSON that describes your expectations
2. The **actual** JSON that should be tested

We try to let you express almost all of your expectations in a flexible, readable
and concise way within the **pattern**. To achieve this, the **pattern** may contain magic
values, that are treated in a certain way.

A good starting point is [[Matching properties and values exactly|Matching-properties-and-values-exactly]] and then reading on from there.