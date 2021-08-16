# [My Project Documentation](../home.md)

# Abstract Class: \queasy\config\loader\FileSystemLoader
### Namespace: [\queasy\config\loader](../namespaces/queasy.config.loader.md)
---
**Summary:**

File system configuration loader class

---
### Constants
* No constants found
---
### Properties
* [private $path](../classes/queasy.config.loader.FileSystemLoader.md#property_path)
---
### Methods
* [public __invoke()](../classes/queasy.config.loader.AbstractLoader.md#method___invoke)
* [public load()](../classes/queasy.config.loader.AbstractLoader.md#method_load)
* [public check()](../classes/queasy.config.loader.FileSystemLoader.md#method_check)
* [public __construct()](../classes/queasy.config.loader.FileSystemLoader.md#method___construct)
* [protected path()](../classes/queasy.config.loader.FileSystemLoader.md#method_path)
---
### Details
* File: [loader/FileSystemLoader.php](../files/loader.FileSystemLoader.md)
* Package: Default
* Class Hierarchy: 
  * [\queasy\config\loader\AbstractLoader](../classes/queasy.config.loader.AbstractLoader.md)
  * \queasy\config\loader\FileSystemLoader
---
## Properties
<a name="property_path"></a>
#### private $path : string
---
**Type:** string
Path to config file
**Details:**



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
Abstract public load() : array
```

**Summary**

Load and return an array containing configuration

**Details:**
* Inherited From: [\queasy\config\loader\AbstractLoader](../classes/queasy.config.loader.AbstractLoader.md)

**Returns:** array - Loaded configuration


<a name="method_check" class="anchor"></a>
#### public check() : boolean

```
public check() : boolean
```

**Summary**

Check if config file exists and is accessible.

**Details:**
* Inherited From: [\queasy\config\loader\FileSystemLoader](../classes/queasy.config.loader.FileSystemLoader.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | On error (file not found or can't be read) |

**Returns:** boolean - True if config file can be accessed


<a name="method___construct" class="anchor"></a>
#### public __construct() 

```
public __construct(string  $path) 
```

**Summary**

Constructor.

**Details:**
* Inherited From: [\queasy\config\loader\FileSystemLoader](../classes/queasy.config.loader.FileSystemLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $path  | Path to config file |




<a name="method_path" class="anchor"></a>
#### protected path() 

```
protected path() 
```

**Summary**

Return config path.

**Details:**
* Inherited From: [\queasy\config\loader\FileSystemLoader](../classes/queasy.config.loader.FileSystemLoader.md)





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
