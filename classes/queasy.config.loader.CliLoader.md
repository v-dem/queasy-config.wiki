# [My Project Documentation](../home.md)

# Class: \queasy\config\loader\CliLoader
### Namespace: [\queasy\config\loader](../namespaces/queasy.config.loader.md)
---
**Summary:**

CLI configuration loader class

---
### Constants
* No constants found
---
### Properties
---
### Methods
* [public __invoke()](../classes/queasy.config.loader.AbstractLoader.md#method___invoke)
* [public load()](../classes/queasy.config.loader.CliLoader.md#method_load)
* [public check()](../classes/queasy.config.loader.CliLoader.md#method_check)
---
### Details
* File: [loader/CliLoader.php](../files/loader.CliLoader.md)
* Package: Default
* Class Hierarchy: 
  * [\queasy\config\loader\AbstractLoader](../classes/queasy.config.loader.AbstractLoader.md)
  * \queasy\config\loader\CliLoader

---
## Methods
<a name="method___invoke" class="anchor"></a>
#### public __invoke() : null&amp;#124;array

```
public __invoke() : null&amp;#124;array
```

**Summary**

Class invokation method representing load()

**Details:**
* Inherited From: [\queasy\config\loader\AbstractLoader](../classes/queasy.config.loader.AbstractLoader.md)

**Returns:** null&#124;array - Loaded configuration, null otherwise


<a name="method_load" class="anchor"></a>
#### public load() : array

```
public load() : array
```

**Summary**

Load and return an array containing configuration.

**Details:**
* Inherited From: [\queasy\config\loader\CliLoader](../classes/queasy.config.loader.CliLoader.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When file is corrupted |

**Returns:** array - Loaded configuration


<a name="method_check" class="anchor"></a>
#### public check() : boolean

```
public check() : boolean
```

**Summary**

Check whether configuration is available and can be loaded

**Details:**
* Inherited From: [\queasy\config\loader\CliLoader](../classes/queasy.config.loader.CliLoader.md)

**Returns:** boolean - True if file can be read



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
