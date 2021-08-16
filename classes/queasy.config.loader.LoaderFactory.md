# [My Project Documentation](../home.md)

# Class: \queasy\config\loader\LoaderFactory
### Namespace: [\queasy\config\loader](../namespaces/queasy.config.loader.md)
---
**Summary:**

Loader factory

---
### Constants
* No constants found
---
### Properties
* [private $defaultLoaders](../classes/queasy.config.loader.LoaderFactory.md#property_defaultLoaders)
* [private $loaders](../classes/queasy.config.loader.LoaderFactory.md#property_loaders)
---
### Methods
* [public register()](../classes/queasy.config.loader.LoaderFactory.md#method_register)
* [public create()](../classes/queasy.config.loader.LoaderFactory.md#method_create)
* [public registered()](../classes/queasy.config.loader.LoaderFactory.md#method_registered)
* [private find()](../classes/queasy.config.loader.LoaderFactory.md#method_find)
---
### Details
* File: [loader/LoaderFactory.php](../files/loader.LoaderFactory.md)
* Package: Default
* Class Hierarchy:
  * \queasy\config\loader\LoaderFactory
---
## Properties
<a name="property_defaultLoaders"></a>
#### private $defaultLoaders : array
---
**Type:** array
Built-in default loaders
**Details:**


<a name="property_loaders"></a>
#### private $loaders : array
---
**Type:** array
Custom loaders
**Details:**



---
## Methods
<a name="method_register" class="anchor"></a>
#### public register() 

```
Static public register(string  $pattern, string  $className, boolean  $ignoreIfRegistered = false) 
```

**Summary**

Register a custom loader.

**Details:**
* Inherited From: [\queasy\config\loader\LoaderFactory](../classes/queasy.config.loader.LoaderFactory.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $pattern  | Regexp pattern for resource paths to handle by this loader |
| <code>string</code> | $className  | Loader class name |
| <code>boolean</code> | $ignoreIfRegistered  | If true, do not throw exception if $pattern is already registered in custom loaders |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\ConfigLoaderException | When $pattern is already registered and $ignoreIfRegistered is false |
| \queasy\config\InvalidArgumentException | When $className does not implement LoaderInterface |




<a name="method_create" class="anchor"></a>
#### public create() 

```
Static public create(string  $path) 
```

**Summary**

Create a loader for specified path.

**Details:**
* Inherited From: [\queasy\config\loader\LoaderFactory](../classes/queasy.config.loader.LoaderFactory.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $path  | Path to resource |
##### Throws:
| Type | Description |
| ---- | ----------- |
| \queasy\config\loader\LoaderNotFoundException | When no loader found for $path |



##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| returns |  | queasy\config\loader\LoaderInterface Loader instance |

<a name="method_registered" class="anchor"></a>
#### public registered() 

```
Static public registered(string  $path) 
```

**Summary**

Check if loader for specified path is registered.

**Details:**
* Inherited From: [\queasy\config\loader\LoaderFactory](../classes/queasy.config.loader.LoaderFactory.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>string</code> | $path  | Path to resource |



##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| returns |  | bool|string Loader class name or false if not found |

<a name="method_find" class="anchor"></a>
#### private find() 

```
Static private find(array  $loaders, string  $path) 
```

**Summary**

Look for a loader for specified path in an array given.

**Details:**
* Inherited From: [\queasy\config\loader\LoaderFactory](../classes/queasy.config.loader.LoaderFactory.md)
##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| <code>array</code> | $loaders  | Array of patterns and loader class names to search in |
| <code>string</code> | $path  | Path to resource |



##### Tags
| Tag | Version | Description |
| --- | ------- | ----------- |
| returns |  | bool|string Loader class name or false if not found |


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
