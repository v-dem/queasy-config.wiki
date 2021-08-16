# [My Project Documentation](../home.md)

# Interface: LoaderInterface
### Namespace: [\queasy\config\loader](../namespaces/queasy.config.loader.md)
---
**Summary:**

Configuration loader interface

---
### Constants
* No constants found
---
### Methods
* [public __invoke()](../classes/queasy.config.loader.LoaderInterface.md#method___invoke)
* [public load()](../classes/queasy.config.loader.LoaderInterface.md#method_load)
* [public check()](../classes/queasy.config.loader.LoaderInterface.md#method_check)

---
### Details
* File: [loader/LoaderInterface.php](../files/loader.LoaderInterface.md)
* Package: \Default
---
## Methods
<a name="method___invoke" class="anchor"></a>
#### public __invoke() : array

```
public __invoke() : array
```

**Summary**

Class invokation method representing load().

**Details:**
* Inherited From: [\queasy\config\loader\LoaderInterface](../classes/queasy.config.loader.LoaderInterface.md)

**Returns:** array - Loaded configuration


<a name="method_load" class="anchor"></a>
#### public load() : array

```
public load() : array
```

**Summary**

Load and return an array containing configuration.

**Details:**
* Inherited From: [\queasy\config\loader\LoaderInterface](../classes/queasy.config.loader.LoaderInterface.md)

**Returns:** array - Loaded configuration


<a name="method_check" class="anchor"></a>
#### public check() : boolean

```
public check() : boolean
```

**Summary**

Check whether configuration is available and can be loaded

**Details:**
* Inherited From: [\queasy\config\loader\LoaderInterface](../classes/queasy.config.loader.LoaderInterface.md)

**Returns:** boolean - True or false or throw exception




---

### Top Namespaces

* [\queasy](../namespaces/queasy.html.md)

---

### Reports
* [Errors - 38](../reports/errors.md)
* [Markers - 0](../reports/markers.md)
* [Deprecated - 0](../reports/deprecated.md)

---

This document was automatically generated from source code comments on 2021-08-16 using [phpDocumentor](http://www.phpdoc.org/) and [fr3nch13/phpdoc-markdown](https://github.com/fr3nch13/phpdoc-markdown)
