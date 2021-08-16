# [My Project Documentation](../home.md)

# Class: \queasy\config\loader\XmlLoader
### Namespace: [\queasy\config\loader](../namespaces/queasy.config.loader.md)
---
**Summary:**

XML configuration loader class

---
### Constants
* No constants found
---
### Properties
* [private $path](../classes/queasy.config.loader.FileSystemLoader.md#property_path)
---
### Methods
* [public __construct()](../classes/queasy.config.loader.FileSystemLoader.md#method___construct)
* [public check()](../classes/queasy.config.loader.AbstractLoader.md#method_check)
* [public __invoke()](../classes/queasy.config.loader.AbstractLoader.md#method___invoke)
* [public load()](../classes/queasy.config.loader.XmlLoader.md#method_load)
* [protected path()](../classes/queasy.config.loader.FileSystemLoader.md#method_path)
* [private buildFromXml()](../classes/queasy.config.loader.XmlLoader.md#method_buildFromXml)
---
### Details
* File: [loader/XmlLoader.php](../files/loader.XmlLoader.md)
* Package: Default
* Class Hierarchy:  
  * [\queasy\config\loader\AbstractLoader](../classes/queasy.config.loader.AbstractLoader.md)
  * [\queasy\config\loader\FileSystemLoader](../classes/queasy.config.loader.FileSystemLoader.md)
  * \queasy\config\loader\XmlLoader
---
## Properties
<a name="property_path"></a>
#### private $path : string
---
**Type:** string
Path to config file
**Details:**
* Inherited From: [\queasy\config\loader\FileSystemLoader](../classes/queasy.config.loader.FileSystemLoader.md)



---
## Methods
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




<a name="method_check" class="anchor"></a>
#### public check() : boolean

```
Abstract public check() : boolean
```

**Summary**

Check whether configuration is available and can be loaded

**Details:**
* Inherited From: [\queasy\config\loader\AbstractLoader](../classes/queasy.config.loader.AbstractLoader.md)

**Returns:** boolean - True if file can be read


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
* Inherited From: [\queasy\config\loader\XmlLoader](../classes/queasy.config.loader.XmlLoader.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When file is corrupted |

**Returns:** array - Loaded configuration


<a name="method_path" class="anchor"></a>
#### protected path() 

```
protected path() 
```

**Summary**

Return config path.

**Details:**
* Inherited From: [\queasy\config\loader\FileSystemLoader](../classes/queasy.config.loader.FileSystemLoader.md)




<a name="method_buildFromXml" class="anchor"></a>
#### private buildFromXml() 

```
private buildFromXml(\SimpleXMLElement  $el) 
```

**Details:**
* Inherited From: [\queasy\config\loader\XmlLoader](../classes/queasy.config.loader.XmlLoader.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>\SimpleXMLElement</code> | $el  |  |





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
