# [My Project Documentation](../home.md)

# Interface: ConfigInterface
### Namespace: [\queasy\config](../namespaces/queasy.config.md)
---
**Summary:**

Configuration interface

---
### Constants
* No constants found
---
### Methods
* [public get()](../classes/queasy.config.ConfigInterface.md#method_get)
* [public need()](../classes/queasy.config.ConfigInterface.md#method_need)
* [public __get()](../classes/queasy.config.ConfigInterface.md#method___get)
* [public __set()](../classes/queasy.config.ConfigInterface.md#method___set)
* [public __isset()](../classes/queasy.config.ConfigInterface.md#method___isset)
* [public __unset()](../classes/queasy.config.ConfigInterface.md#method___unset)
* [public __invoke()](../classes/queasy.config.ConfigInterface.md#method___invoke)
* [public regex()](../classes/queasy.config.ConfigInterface.md#method_regex)
* [public merge()](../classes/queasy.config.ConfigInterface.md#method_merge)
* [public toArray()](../classes/queasy.config.ConfigInterface.md#method_toArray)

---
### Details
* File: [ConfigInterface.php](../files/ConfigInterface.md)
* Package: \Default
* Parents:
  * []()
  * []()
  * []()
---
## Methods
<a name="method_get" class="anchor"></a>
#### public get() : mixed

```
public get(string  $name, mixed&amp;#124;null  $default = null) : mixed
```

**Summary**

Get an option value from configuration by name provided, or return $default, or null if $default not set.

**Details:**
* Inherited From: [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Config option name |
| <code>mixed&#124;null</code> | $default  | Value to be returned if option $name is missing |

**Returns:** mixed - Option value


<a name="method_need" class="anchor"></a>
#### public need() : mixed

```
public need(string  $name) : mixed
```

**Summary**

Get an option value from configuration by name provided.

**Details:**
* Inherited From: [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Config option name |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\ConfigException | When $name option is missing |

**Returns:** mixed - Option value or $default if $name option is missing


<a name="method___get" class="anchor"></a>
#### public __get() : mixed&amp;#124;null

```
public __get(string  $name) : mixed&amp;#124;null
```

**Summary**

Get an option value from configuration by option name provided like a object property.

**Details:**
* Inherited From: [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Option name |

**Returns:** mixed&#124;null - Option value or null if option is missing


<a name="method___set" class="anchor"></a>
#### public __set() 

```
public __set(string  $name, mixed  $value) 
```

**Summary**

Set an option value.

**Details:**
* Inherited From: [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Option name |
| <code>mixed</code> | $value  | Option value |




<a name="method___isset" class="anchor"></a>
#### public __isset() : boolean

```
public __isset(string  $name) : boolean
```

**Summary**

Check if an option exists in config.

**Details:**
* Inherited From: [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Option name |

**Returns:** boolean - True if an option exists, false otherwise


<a name="method___unset" class="anchor"></a>
#### public __unset() 

```
public __unset(string  $name) 
```

**Summary**

Unset option in config.

**Details:**
* Inherited From: [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Option name |




<a name="method___invoke" class="anchor"></a>
#### public __invoke() : mixed

```
public __invoke(string  $name, string  $default = null) : mixed
```

**Summary**

Call class instance as a get() function.

**Details:**
* Inherited From: [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Option name |
| <code>string</code> | $default  | Default option value (optional) |

**Returns:** mixed - Option value or $default if $name option is missing


<a name="method_regex" class="anchor"></a>
#### public regex() : \queasy\config\ConfigInterface

```
public regex(string  $regex) : \queasy\config\ConfigInterface
```

**Summary**

Search for config keys using regular expression.

**Details:**
* Inherited From: [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $regex  | Regular expression |

**Returns:** <a href="../classes/queasy.config.ConfigInterface.html">\queasy\config\ConfigInterface</a> - Config instance containing key/option pairs found.


<a name="method_merge" class="anchor"></a>
#### public merge() 

```
public merge(array&amp;#124;\queasy\config\ArrayAccess&amp;#124;\queasy\config\Iterator  $array) 
```

**Summary**

Search for config keys using regular expression.

**Details:**
* Inherited From: [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array&#124;\queasy\config\ArrayAccess&#124;\queasy\config\Iterator</code> | $array  | Array to merge with |




<a name="method_toArray" class="anchor"></a>
#### public toArray() : array

```
public toArray() : array
```

**Summary**

Convert all configuration structure into a regular array.

**Details:**
* Inherited From: [\queasy\config\ConfigInterface](../classes/queasy.config.ConfigInterface.md)

**Returns:** array - Configuration represented as a regular array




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
