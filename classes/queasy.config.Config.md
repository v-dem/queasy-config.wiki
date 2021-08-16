# [My Project Documentation](../home.md)

# Class: \queasy\config\Config
### Namespace: [\queasy\config](../namespaces/queasy.config.md)
---
**Summary:**

Main configuration class

---
### Constants
* [ DEFAULT_PATH](../classes/queasy.config.Config.md#constant_DEFAULT_PATH)
* [ QUEASY_MARKER](../classes/queasy.config.Config.md#constant_QUEASY_MARKER)
---
### Properties
* [private $data](../classes/queasy.config.AbstractConfig.md#property_data)
* [private $parent](../classes/queasy.config.AbstractConfig.md#property_parent)
---
### Methods
* [public __construct()](../classes/queasy.config.Config.md#method___construct)
* [public __get()](../classes/queasy.config.Config.md#method___get)
* [public __invoke()](../classes/queasy.config.AbstractConfig.md#method___invoke)
* [public __set()](../classes/queasy.config.Config.md#method___set)
* [public __isset()](../classes/queasy.config.Config.md#method___isset)
* [public __unset()](../classes/queasy.config.Config.md#method___unset)
* [public get()](../classes/queasy.config.Config.md#method_get)
* [public need()](../classes/queasy.config.Config.md#method_need)
* [public rewind()](../classes/queasy.config.Config.md#method_rewind)
* [public current()](../classes/queasy.config.Config.md#method_current)
* [public next()](../classes/queasy.config.Config.md#method_next)
* [public key()](../classes/queasy.config.Config.md#method_key)
* [public valid()](../classes/queasy.config.Config.md#method_valid)
* [public count()](../classes/queasy.config.Config.md#method_count)
* [public offsetExists()](../classes/queasy.config.Config.md#method_offsetExists)
* [public offsetGet()](../classes/queasy.config.Config.md#method_offsetGet)
* [public offsetUnset()](../classes/queasy.config.Config.md#method_offsetUnset)
* [public offsetSet()](../classes/queasy.config.Config.md#method_offsetSet)
* [public regex()](../classes/queasy.config.Config.md#method_regex)
* [public merge()](../classes/queasy.config.Config.md#method_merge)
* [public toArray()](../classes/queasy.config.Config.md#method_toArray)
* [protected setData()](../classes/queasy.config.AbstractConfig.md#method_setData)
* [protected data()](../classes/queasy.config.Config.md#method_data)
* [protected setParent()](../classes/queasy.config.AbstractConfig.md#method_setParent)
* [protected parent()](../classes/queasy.config.AbstractConfig.md#method_parent)
* [protected item()](../classes/queasy.config.Config.md#method_item)
---
### Details
* File: [Config.php](../files/Config.md)
* Package: Default
* Class Hierarchy: 
  * [\queasy\config\AbstractConfig](../classes/queasy.config.AbstractConfig.md)
  * \queasy\config\Config
---
## Constants
<a name="constant_DEFAULT_PATH" class="anchor"></a>
###### DEFAULT_PATH
```
DEFAULT_PATH = 'queasy-config.php'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

<a name="constant_QUEASY_MARKER" class="anchor"></a>
###### QUEASY_MARKER
```
QUEASY_MARKER = '@queasy:'
```

| Tag | Version | Desc |
| --- | ------- | ---- |

---
## Properties
<a name="property_data"></a>
#### private $data : string|array|null
---
**Type:** string|array|null
Config data or path to data
**Details:**
* Inherited From: [\queasy\config\AbstractConfig](../classes/queasy.config.AbstractConfig.md)


<a name="property_parent"></a>
#### private $parent : \queasy\config\ConfigInterface|null
---
**Type:** <a href="../classes/queasy.config.ConfigInterface.html">\queasy\config\ConfigInterface</a>|null
Reference to parent config
**Details:**
* Inherited From: [\queasy\config\AbstractConfig](../classes/queasy.config.AbstractConfig.md)



---
## Methods
<a name="method___construct" class="anchor"></a>
#### public __construct() 

```
public __construct(string&amp;#124;array&amp;#124;null  $data = null, \queasy\config\ConfigInterface  $parent = null) 
```

**Summary**

Constructor.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string&#124;array&#124;null</code> | $data  | Array with configuration data, or path to a config file, or null to load config from path
     specified by QUEASY_CONFIG_PATH constant if present, or from default path |
| <code><a href="../classes/queasy.config.ConfigInterface.html">\queasy\config\ConfigInterface</a></code> | $parent  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\InvalidPathException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |




<a name="method___get" class="anchor"></a>
#### public __get() : mixed&amp;#124;null

```
public __get(string  $name) : mixed&amp;#124;null
```

**Summary**

Get an option value from configuration by option name provided like a object property.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Config option name |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |

**Returns:** mixed&#124;null - Option value or null if $name is missing in config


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


<a name="method___set" class="anchor"></a>
#### public __set() 

```
public __set(  $name,   $value) 
```

**Summary**

Not implemented.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $name  |  |
| <code></code> | $value  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\ReadOnlyException |  |




<a name="method___isset" class="anchor"></a>
#### public __isset() : boolean

```
public __isset(string  $name) : boolean
```

**Summary**

Check if $name option is present.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Config option name |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |

**Returns:** boolean - True if present, false if not


<a name="method___unset" class="anchor"></a>
#### public __unset() 

```
public __unset(  $name) 
```

**Summary**

Not implemented.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $name  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\ReadOnlyException |  |




<a name="method_get" class="anchor"></a>
#### public get() : mixed

```
public get(string  $name, mixed  $default = null) : mixed
```

**Summary**

Get an option value from configuration by option name or return default value if provided or return null.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Config option name |
| <code>mixed</code> | $default  | Value to be returned if $name option is missing |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |

**Returns:** mixed - Option value or $default if $name option is missing in config


<a name="method_need" class="anchor"></a>
#### public need() : mixed

```
public need(string  $name) : mixed
```

**Summary**

Get an option value from configuration by option name.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Config option name |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |
| \queasy\config\MissingOptionException | When $name option is missing |

**Returns:** mixed - Option value


<a name="method_rewind" class="anchor"></a>
#### public rewind() 

```
public rewind() 
```

**Summary**

Move config array pointer to the beginning.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |




<a name="method_current" class="anchor"></a>
#### public current() 

```
public current() 
```

**Summary**

Get current config array item.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |




<a name="method_next" class="anchor"></a>
#### public next() 

```
public next() 
```

**Summary**

Move to the next config array item and return it.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |




<a name="method_key" class="anchor"></a>
#### public key() 

```
public key() 
```

**Summary**

Return current config array key.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |




<a name="method_valid" class="anchor"></a>
#### public valid() 

```
public valid() 
```

**Summary**

Validate current config array key.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |




<a name="method_count" class="anchor"></a>
#### public count() : integer

```
public count() : integer
```

**Summary**

Return number of items in a current configuration level.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |

**Returns:** integer - Number of items


<a name="method_offsetExists" class="anchor"></a>
#### public offsetExists() : boolean

```
public offsetExists(string  $name) : boolean
```

**Summary**

Check if $name option is present.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Config option name |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |

**Returns:** boolean - True if present, false if not


<a name="method_offsetGet" class="anchor"></a>
#### public offsetGet() : mixed

```
public offsetGet(string  $name) : mixed
```

**Summary**

Get an option value from config by option $name or throw ConfigException if option is missing.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $name  | Config option name |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails, in case of missing or corrupted (doesn't returning an array) file |

**Returns:** mixed - Config option value


<a name="method_offsetUnset" class="anchor"></a>
#### public offsetUnset() 

```
public offsetUnset(  $name) 
```

**Summary**

Not implemented.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $name  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\BadMethodCallException |  |




<a name="method_offsetSet" class="anchor"></a>
#### public offsetSet() 

```
public offsetSet(  $name,   $value) 
```

**Summary**

Not implemeted.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $name  |  |
| <code></code> | $value  |  |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\BadMethodCallException |  |




<a name="method_regex" class="anchor"></a>
#### public regex() : \queasy\config\ConfigInterface

```
public regex(string  $regex) : \queasy\config\ConfigInterface
```

**Summary**

Search for config keys using regular expression.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $regex  | Regular expression |

**Returns:** <a href="../classes/queasy.config.ConfigInterface.html">\queasy\config\ConfigInterface</a> - Config instance containing key/option pairs found.


<a name="method_merge" class="anchor"></a>
#### public merge() 

```
public merge(  $array) 
```

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code></code> | $array  |  |




<a name="method_toArray" class="anchor"></a>
#### public toArray() : array

```
public toArray() : array
```

**Summary**

Convert all configuration structure into a regular array.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When any of included configuration files are missing or corrupted (doesn't return an array) |

**Returns:** array - Configuration represented as a regular array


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
#### protected data() : \queasy\config\&amp;array

```
protected data() : \queasy\config\&amp;array
```

**Summary**

Check if data is loaded, and try to load it using loader if not.

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When configuration load attempt fails,
         in case of missing or corrupted (doesn't returning an array) file |

**Returns:** \queasy\config\&array - A reference to array containing config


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


<a name="method_item" class="anchor"></a>
#### protected item() : \queasy\config\ConfigInterface&amp;#124;mixed

```
protected item(mixed  $item) : \queasy\config\ConfigInterface&amp;#124;mixed
```

**Summary**

Check if $item is an array and if yes return ConfigInterface instance that encapsulates this array,
if $item is instance of ConfigInterface, set $this as his parent, in other way return $item as is.

**Description**

If $item starts with "@queasy:" then run eval() for the rest of the string (to support multi-file configs
for formats other than PHP)

**Details:**
* Inherited From: [\queasy\config\Config](../classes/queasy.config.Config.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>mixed</code> | $item  | An item to check |

**Returns:** <a href="../classes/queasy.config.ConfigInterface.html">\queasy\config\ConfigInterface</a>&#124;mixed - ConfigInterface instance if $item was an array, or $item as is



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
