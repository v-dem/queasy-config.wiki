# [My Project Documentation](../home.md)

# Abstract Class: \queasy\config\AbstractConfig
### Namespace: [\queasy\config](../namespaces/queasy.config.md)
---
**Summary:**

Abstract configuration class

---
### Constants
* No constants found
---
### Properties
* [private $data](../classes/queasy.config.AbstractConfig.md#property_data)
* [private $parent](../classes/queasy.config.AbstractConfig.md#property_parent)
---
### Methods
* [public __construct()](../classes/queasy.config.AbstractConfig.md#method___construct)
* [public __get()](../classes/queasy.config.AbstractConfig.md#method___get)
* [public __invoke()](../classes/queasy.config.AbstractConfig.md#method___invoke)
* [protected setData()](../classes/queasy.config.AbstractConfig.md#method_setData)
* [protected data()](../classes/queasy.config.AbstractConfig.md#method_data)
* [protected setParent()](../classes/queasy.config.AbstractConfig.md#method_setParent)
* [protected parent()](../classes/queasy.config.AbstractConfig.md#method_parent)
---
### Details
* File: [AbstractConfig.php](../files/AbstractConfig.md)
* Package: Default
* Class Hierarchy:
  * \queasy\config\AbstractConfig
* Implements:
  * [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)
---
## Properties
<a name="property_data"></a>
#### private $data : string|array|null
---
**Type:** string|array|null
Config data or path to data
**Details:**


<a name="property_parent"></a>
#### private $parent : \queasy\config\ConfigInterface|null
---
**Type:** <a href="../classes/queasy.config.ConfigInterface.html">\queasy\config\ConfigInterface</a>|null
Reference to parent config
**Details:**



---
## Methods
<a name="method___construct" class="anchor"></a>
#### public __construct() 

```
public __construct(mixed  $data = null, \queasy\config\ConfigInterface  $parent = null) 
```

**Summary**

Constructor.

**Details:**
* Inherited From: [\queasy\config\AbstractConfig](../classes/queasy.config.AbstractConfig.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $data  | Configuration data |
| <code><a href="../classes/queasy.config.ConfigInterface.html">\queasy\config\ConfigInterface</a></code> | $parent  |  |




<a name="method___get" class="anchor"></a>
#### public __get() : mixed&amp;#124;null

```
public __get(string  $name) : mixed&amp;#124;null
```

**Summary**

Get an option value from configuration by option name provided like a object property.

**Details:**
* Inherited From: [\queasy\config\AbstractConfig](../classes/queasy.config.AbstractConfig.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Option name |

**Returns:** mixed&#124;null - Option value or null if option is missing


<a name="method___invoke" class="anchor"></a>
#### public __invoke() : mixed

```
public __invoke(string  $name, string  $default = null) : mixed
```

**Summary**

Call class instance as a function.

**Details:**
* Inherited From: [\queasy\config\AbstractConfig](../classes/queasy.config.AbstractConfig.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Option name |
| <code>string</code> | $default  | Default option value (optional) |

**Returns:** mixed - Option value or $default if $name option is missing


<a name="method_setData" class="anchor"></a>
#### protected setData() 

```
protected setData(mixed  $data) 
```

**Summary**

Set config data

**Details:**
* Inherited From: [\queasy\config\AbstractConfig](../classes/queasy.config.AbstractConfig.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $data  | Config data |




<a name="method_data" class="anchor"></a>
#### protected data() : \queasy\config\&amp;mixed

```
protected data() : \queasy\config\&amp;mixed
```

**Summary**

Return config data

**Details:**
* Inherited From: [\queasy\config\AbstractConfig](../classes/queasy.config.AbstractConfig.md)

**Returns:** \queasy\config\&mixed - Config data


<a name="method_setParent" class="anchor"></a>
#### protected setParent() 

```
protected setParent(\queasy\config\ConfigInterface&amp;#124;null  $parent = null) 
```

**Summary**

Set parent configuration object.

**Details:**
* Inherited From: [\queasy\config\AbstractConfig](../classes/queasy.config.AbstractConfig.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code><a href="../classes/queasy.config.ConfigInterface.html">\queasy\config\ConfigInterface</a>&#124;null</code> | $parent  | Parent config instance |




<a name="method_parent" class="anchor"></a>
#### protected parent() : \queasy\config\ConfigInterface&amp;#124;null

```
protected parent() : \queasy\config\ConfigInterface&amp;#124;null
```

**Summary**

Return parent configuration object.

**Details:**
* Inherited From: [\queasy\config\AbstractConfig](../classes/queasy.config.AbstractConfig.md)

**Returns:** <a href="../classes/queasy.config.ConfigInterface.html">\queasy\config\ConfigInterface</a>&#124;null - Parent config instance or null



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
