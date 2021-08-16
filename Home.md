## Table of contents

- [\queasy\config\ConfigInterface (interface)](#interface-queasyconfigconfiginterface)
- [\queasy\config\ReadOnlyException](#class-queasyconfigreadonlyexception)
- [\queasy\config\MissingOptionException](#class-queasyconfigmissingoptionexception)
- [\queasy\config\ConfigException](#class-queasyconfigconfigexception)
- [\queasy\config\AbstractConfig (abstract)](#class-queasyconfigabstractconfig-abstract)
- [\queasy\config\Config](#class-queasyconfigconfig)
- [\queasy\config\ConfigAwareInterface (interface)](#interface-queasyconfigconfigawareinterface)
- [\queasy\config\InvalidPathException](#class-queasyconfiginvalidpathexception)
- [\queasy\config\loader\AbstractLoader (abstract)](#class-queasyconfigloaderabstractloader-abstract)
- [\queasy\config\loader\LoaderInterface (interface)](#interface-queasyconfigloaderloaderinterface)
- [\queasy\config\loader\JsonLoader](#class-queasyconfigloaderjsonloader)
- [\queasy\config\loader\CorruptedException](#class-queasyconfigloadercorruptedexception)
- [\queasy\config\loader\NotFoundException](#class-queasyconfigloadernotfoundexception)
- [\queasy\config\loader\PhpLoader](#class-queasyconfigloaderphploader)
- [\queasy\config\loader\NotImplementedException](#class-queasyconfigloadernotimplementedexception)
- [\queasy\config\loader\LoaderNotFoundException](#class-queasyconfigloaderloadernotfoundexception)
- [\queasy\config\loader\FileSystemLoader (abstract)](#class-queasyconfigloaderfilesystemloader-abstract)
- [\queasy\config\loader\XmlLoader](#class-queasyconfigloaderxmlloader)
- [\queasy\config\loader\LoaderFactory](#class-queasyconfigloaderloaderfactory)
- [\queasy\config\loader\IniLoader](#class-queasyconfigloaderiniloader)
- [\queasy\config\loader\AlreadyRegisteredException](#class-queasyconfigloaderalreadyregisteredexception)
- [\queasy\config\loader\ConfigLoaderException](#class-queasyconfigloaderconfigloaderexception)
- [\queasy\config\loader\CliLoader](#class-queasyconfigloadercliloader)

<hr /><a id="interface-queasyconfigconfiginterface"></a>
### Interface: \queasy\config\ConfigInterface

> Configuration interface

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__get(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>mixed/null Option value or null if option is missing</em><br /><em>Get an option value from configuration by option name provided like a object property.</em> |
| public | <strong>__invoke(</strong><em>string</em> <strong>$name</strong>, <em>string</em> <strong>$default=null</strong>)</strong> : <em>mixed Option value or $default if $name option is missing</em><br /><em>Call class instance as a get() function.</em> |
| public | <strong>__isset(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>bool True if an option exists, false otherwise</em><br /><em>Check if an option exists in config.</em> |
| public | <strong>__set(</strong><em>string</em> <strong>$name</strong>, <em>mixed</em> <strong>$value</strong>)</strong> : <em>void</em><br /><em>Set an option value.</em> |
| public | <strong>__unset(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>void</em><br /><em>Unset option in config.</em> |
| public | <strong>get(</strong><em>string</em> <strong>$name</strong>, <em>mixed/null</em> <strong>$default=null</strong>)</strong> : <em>mixed Option value</em><br /><em>Get an option value from configuration by name provided, or return $default, or null if $default not set.</em> |
| public | <strong>merge(</strong><em>array/\queasy\config\ArrayAccess/\queasy\config\Iterator</em> <strong>$array</strong>)</strong> : <em>void</em><br /><em>Search for config keys using regular expression.</em> |
| public | <strong>need(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>mixed Option value or $default if $name option is missing</em><br /><em>Get an option value from configuration by name provided.</em> |
| public | <strong>regex(</strong><em>string</em> <strong>$regex</strong>)</strong> : <em>ConfigInterface Config instance containing key/option pairs found.</em><br /><em>Search for config keys using regular expression.</em> |
| public | <strong>toArray()</strong> : <em>array Configuration represented as a regular array</em><br /><em>Convert all configuration structure into a regular array.</em> |

*This class implements \Iterator, \ArrayAccess, \Countable, \Traversable*

<hr /><a id="class-queasyconfigreadonlyexception"></a>
### Class: \queasy\config\ReadOnlyException

> Configuration exception class - Missing required config option

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$method</strong>)</strong> : <em>void</em><br /><em>Constructor.</em> |

*This class extends [\queasy\config\ConfigException](#class-queasyconfigconfigexception)*

*This class implements \Throwable*

<hr /><a id="class-queasyconfigmissingoptionexception"></a>
### Class: \queasy\config\MissingOptionException

> Configuration exception class - Missing required config option

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>void</em><br /><em>Constructor.</em> |

*This class extends [\queasy\config\ConfigException](#class-queasyconfigconfigexception)*

*This class implements \Throwable*

<hr /><a id="class-queasyconfigconfigexception"></a>
### Class: \queasy\config\ConfigException

> Configuration exception class

| Visibility | Function |
|:-----------|:---------|

*This class extends \Exception*

*This class implements \Throwable*

<hr /><a id="class-queasyconfigabstractconfig-abstract"></a>
### Class: \queasy\config\AbstractConfig (abstract)

> Abstract configuration class

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>mixed</em> <strong>$data=null</strong>, <em>[\queasy\config\ConfigInterface](#interface-queasyconfigconfiginterface)</em> <strong>$parent=null</strong>)</strong> : <em>void</em><br /><em>Constructor.</em> |
| public | <strong>__get(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>mixed/null Option value or null if option is missing</em><br /><em>Get an option value from configuration by option name provided like a object property.</em> |
| public | <strong>__invoke(</strong><em>string</em> <strong>$name</strong>, <em>string</em> <strong>$default=null</strong>)</strong> : <em>mixed Option value or $default if $name option is missing</em><br /><em>Call class instance as a function.</em> |
| protected | <strong>data()</strong> : <em>&mixed Config data</em><br /><em>Return config data</em> |
| protected | <strong>parent()</strong> : <em>[\queasy\config\ConfigInterface](#interface-queasyconfigconfiginterface)/null Parent config instance or null</em><br /><em>Return parent configuration object.</em> |
| protected | <strong>setData(</strong><em>mixed</em> <strong>$data</strong>)</strong> : <em>void</em><br /><em>Set config data</em> |
| protected | <strong>setParent(</strong><em>[\queasy\config\ConfigInterface](#interface-queasyconfigconfiginterface)/null/[\queasy\config\ConfigInterface](#interface-queasyconfigconfiginterface)</em> <strong>$parent=null</strong>)</strong> : <em>void</em><br /><em>Set parent configuration object.</em> |

*This class implements [\queasy\config\ConfigInterface](#interface-queasyconfigconfiginterface), \Traversable, \Countable, \ArrayAccess, \Iterator*

<hr /><a id="class-queasyconfigconfig"></a>
### Class: \queasy\config\Config

> Main configuration class

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string/array/null</em> <strong>$data=null</strong>, <em>[\queasy\config\ConfigInterface](#interface-queasyconfigconfiginterface)</em> <strong>$parent=null</strong>)</strong> : <em>void</em><br /><em>Constructor. specified by QUEASY_CONFIG_PATH constant if present, or from default path</em> |
| public | <strong>__get(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>mixed/null Option value or null if $name is missing in config</em><br /><em>Get an option value from configuration by option name provided like a object property.</em> |
| public | <strong>__isset(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>boolean True if present, false if not</em><br /><em>Check if $name option is present.</em> |
| public | <strong>__set(</strong><em>mixed</em> <strong>$name</strong>, <em>mixed</em> <strong>$value</strong>)</strong> : <em>void</em><br /><em>Not implemented.</em> |
| public | <strong>__unset(</strong><em>mixed</em> <strong>$name</strong>)</strong> : <em>void</em><br /><em>Not implemented.</em> |
| public | <strong>count()</strong> : <em>int Number of items</em><br /><em>Return number of items in a current configuration level.</em> |
| public | <strong>current()</strong> : <em>void</em><br /><em>Get current config array item.</em> |
| public | <strong>get(</strong><em>string</em> <strong>$name</strong>, <em>mixed</em> <strong>$default=null</strong>)</strong> : <em>mixed Option value or $default if $name option is missing in config</em><br /><em>Get an option value from configuration by option name or return default value if provided or return null.</em> |
| public | <strong>key()</strong> : <em>void</em><br /><em>Return current config array key.</em> |
| public | <strong>merge(</strong><em>mixed</em> <strong>$array</strong>)</strong> : <em>void</em> |
| public | <strong>need(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>mixed Option value</em><br /><em>Get an option value from configuration by option name.</em> |
| public | <strong>next()</strong> : <em>void</em><br /><em>Move to the next config array item and return it.</em> |
| public | <strong>offsetExists(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>boolean True if present, false if not</em><br /><em>Check if $name option is present.</em> |
| public | <strong>offsetGet(</strong><em>string</em> <strong>$name</strong>)</strong> : <em>mixed Config option value</em><br /><em>Get an option value from config by option $name or throw ConfigException if option is missing.</em> |
| public | <strong>offsetSet(</strong><em>mixed</em> <strong>$name</strong>, <em>mixed</em> <strong>$value</strong>)</strong> : <em>void</em><br /><em>Not implemeted.</em> |
| public | <strong>offsetUnset(</strong><em>mixed</em> <strong>$name</strong>)</strong> : <em>void</em><br /><em>Not implemented.</em> |
| public | <strong>regex(</strong><em>string</em> <strong>$regex</strong>)</strong> : <em>ConfigInterface Config instance containing key/option pairs found.</em><br /><em>Search for config keys using regular expression.</em> |
| public | <strong>rewind()</strong> : <em>void</em><br /><em>Move config array pointer to the beginning.</em> |
| public | <strong>toArray()</strong> : <em>array Configuration represented as a regular array</em><br /><em>Convert all configuration structure into a regular array.</em> |
| public | <strong>valid()</strong> : <em>void</em><br /><em>Validate current config array key.</em> |
| protected | <strong>data()</strong> : <em>&array A reference to array containing config</em><br /><em>Check if data is loaded, and try to load it using loader if not.</em> |
| protected | <strong>item(</strong><em>mixed</em> <strong>$item</strong>)</strong> : <em>[\queasy\config\ConfigInterface](#interface-queasyconfigconfiginterface)/mixed ConfigInterface instance if $item was an array, or $item as is</em><br /><em>Check if $item is an array and if yes return ConfigInterface instance that encapsulates this array, if $item is instance of ConfigInterface, set $this as his parent, in other way return $item as is. If $item starts with "@queasy:" then run eval() for the rest of the string (to support multi-file configs for formats other than PHP)</em> |

*This class extends [\queasy\config\AbstractConfig](#class-queasyconfigabstractconfig-abstract)*

*This class implements \Iterator, \ArrayAccess, \Countable, \Traversable, [\queasy\config\ConfigInterface](#interface-queasyconfigconfiginterface)*

<hr /><a id="interface-queasyconfigconfigawareinterface"></a>
### Interface: \queasy\config\ConfigAwareInterface

> Describes a config-aware instance.

| Visibility | Function |
|:-----------|:---------|
| public | <strong>setConfig(</strong><em>[\queasy\config\ConfigInterface](#interface-queasyconfigconfiginterface)</em> <strong>$config</strong>)</strong> : <em>void</em><br /><em>Sets a config instance on the object.</em> |

<hr /><a id="class-queasyconfiginvalidpathexception"></a>
### Class: \queasy\config\InvalidPathException

> Configuration exception class - Invalid config path type

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$type</strong>)</strong> : <em>void</em><br /><em>Constructor.</em> |

*This class extends [\queasy\config\ConfigException](#class-queasyconfigconfigexception)*

*This class implements \Throwable*

<hr /><a id="class-queasyconfigloaderabstractloader-abstract"></a>
### Class: \queasy\config\loader\AbstractLoader (abstract)

> Configuration loader abstraction

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__invoke()</strong> : <em>null/array Loaded configuration, null otherwise</em><br /><em>Class invokation method representing load()</em> |
| public | <strong>abstract check()</strong> : <em>boolean True if file can be read</em><br /><em>Check whether configuration is available and can be loaded</em> |
| public | <strong>abstract load()</strong> : <em>array Loaded configuration</em><br /><em>Load and return an array containing configuration</em> |

*This class implements [\queasy\config\loader\LoaderInterface](#interface-queasyconfigloaderloaderinterface)*

<hr /><a id="interface-queasyconfigloaderloaderinterface"></a>
### Interface: \queasy\config\loader\LoaderInterface

> Configuration loader interface

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__invoke()</strong> : <em>array Loaded configuration</em><br /><em>Class invokation method representing load().</em> |
| public | <strong>check()</strong> : <em>boolean True or false or throw exception</em><br /><em>Check whether configuration is available and can be loaded</em> |
| public | <strong>load()</strong> : <em>array Loaded configuration</em><br /><em>Load and return an array containing configuration.</em> |

<hr /><a id="class-queasyconfigloaderjsonloader"></a>
### Class: \queasy\config\loader\JsonLoader

> JSON configuration loader class

| Visibility | Function |
|:-----------|:---------|
| public | <strong>load()</strong> : <em>array Loaded configuration</em><br /><em>Load and return an array containing configuration.</em> |

*This class extends [\queasy\config\loader\FileSystemLoader](#class-queasyconfigloaderfilesystemloader-abstract)*

*This class implements [\queasy\config\loader\LoaderInterface](#interface-queasyconfigloaderloaderinterface)*

<hr /><a id="class-queasyconfigloadercorruptedexception"></a>
### Class: \queasy\config\loader\CorruptedException

> Configuration loader exception class - Config file is corrupted

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$path</strong>)</strong> : <em>void</em><br /><em>Constructor.</em> |

*This class extends [\queasy\config\loader\ConfigLoaderException](#class-queasyconfigloaderconfigloaderexception)*

*This class implements \Throwable*

<hr /><a id="class-queasyconfigloadernotfoundexception"></a>
### Class: \queasy\config\loader\NotFoundException

> Configuration loader exception class - Config file not found

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$path</strong>)</strong> : <em>void</em><br /><em>Constructor.</em> |

*This class extends [\queasy\config\loader\ConfigLoaderException](#class-queasyconfigloaderconfigloaderexception)*

*This class implements \Throwable*

<hr /><a id="class-queasyconfigloaderphploader"></a>
### Class: \queasy\config\loader\PhpLoader

> Standard (PHP-based) configuration loader class

| Visibility | Function |
|:-----------|:---------|
| public | <strong>load()</strong> : <em>array Loaded configuration</em><br /><em>Load and return an array containing configuration.</em> |

*This class extends [\queasy\config\loader\FileSystemLoader](#class-queasyconfigloaderfilesystemloader-abstract)*

*This class implements [\queasy\config\loader\LoaderInterface](#interface-queasyconfigloaderloaderinterface)*

<hr /><a id="class-queasyconfigloadernotimplementedexception"></a>
### Class: \queasy\config\loader\NotImplementedException

> Configuration loader exception class - LoaderInterface not implemented

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$className</strong>)</strong> : <em>void</em><br /><em>Constructor.</em> |

*This class extends [\queasy\config\loader\ConfigLoaderException](#class-queasyconfigloaderconfigloaderexception)*

*This class implements \Throwable*

<hr /><a id="class-queasyconfigloaderloadernotfoundexception"></a>
### Class: \queasy\config\loader\LoaderNotFoundException

> Configuration loader exception class - Config loader not found

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$path</strong>)</strong> : <em>void</em><br /><em>Constructor.</em> |

*This class extends [\queasy\config\loader\ConfigLoaderException](#class-queasyconfigloaderconfigloaderexception)*

*This class implements \Throwable*

<hr /><a id="class-queasyconfigloaderfilesystemloader-abstract"></a>
### Class: \queasy\config\loader\FileSystemLoader (abstract)

> File system configuration loader class

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$path</strong>)</strong> : <em>void</em><br /><em>Constructor.</em> |
| public | <strong>check()</strong> : <em>bool True if config file can be accessed</em><br /><em>Check if config file exists and is accessible.</em> |
| protected | <strong>path()</strong> : <em>void</em><br /><em>Return config path.</em> |

*This class extends [\queasy\config\loader\AbstractLoader](#class-queasyconfigloaderabstractloader-abstract)*

*This class implements [\queasy\config\loader\LoaderInterface](#interface-queasyconfigloaderloaderinterface)*

<hr /><a id="class-queasyconfigloaderxmlloader"></a>
### Class: \queasy\config\loader\XmlLoader

> XML configuration loader class

| Visibility | Function |
|:-----------|:---------|
| public | <strong>load()</strong> : <em>array Loaded configuration</em><br /><em>Load and return an array containing configuration.</em> |

*This class extends [\queasy\config\loader\FileSystemLoader](#class-queasyconfigloaderfilesystemloader-abstract)*

*This class implements [\queasy\config\loader\LoaderInterface](#interface-queasyconfigloaderloaderinterface)*

<hr /><a id="class-queasyconfigloaderloaderfactory"></a>
### Class: \queasy\config\loader\LoaderFactory

> Loader factory

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>create(</strong><em>string</em> <strong>$path</strong>)</strong> : <em>mixed</em><br /><em>Create a loader for specified path.</em> |
| public static | <strong>register(</strong><em>string</em> <strong>$pattern</strong>, <em>string</em> <strong>$className</strong>, <em>bool</em> <strong>$ignoreIfRegistered=false</strong>)</strong> : <em>void</em><br /><em>Register a custom loader.</em> |
| public static | <strong>registered(</strong><em>string</em> <strong>$path</strong>)</strong> : <em>void</em><br /><em>Check if loader for specified path is registered.</em> |

<hr /><a id="class-queasyconfigloaderiniloader"></a>
### Class: \queasy\config\loader\IniLoader

> INI file configuration loader class

| Visibility | Function |
|:-----------|:---------|
| public | <strong>load()</strong> : <em>array Loaded configuration</em><br /><em>Load and return an array containing configuration.</em> |

*This class extends [\queasy\config\loader\FileSystemLoader](#class-queasyconfigloaderfilesystemloader-abstract)*

*This class implements [\queasy\config\loader\LoaderInterface](#interface-queasyconfigloaderloaderinterface)*

<hr /><a id="class-queasyconfigloaderalreadyregisteredexception"></a>
### Class: \queasy\config\loader\AlreadyRegisteredException

> Configuration loader exception class - Loader already registered

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$pattern</strong>)</strong> : <em>void</em><br /><em>Constructor.</em> |

*This class extends [\queasy\config\loader\ConfigLoaderException](#class-queasyconfigloaderconfigloaderexception)*

*This class implements \Throwable*

<hr /><a id="class-queasyconfigloaderconfigloaderexception"></a>
### Class: \queasy\config\loader\ConfigLoaderException

> Configuration loader exception class

| Visibility | Function |
|:-----------|:---------|

*This class extends [\queasy\config\ConfigException](#class-queasyconfigconfigexception)*

*This class implements \Throwable*

<hr /><a id="class-queasyconfigloadercliloader"></a>
### Class: \queasy\config\loader\CliLoader

> CLI configuration loader class

| Visibility | Function |
|:-----------|:---------|
| public | <strong>check()</strong> : <em>void</em> |
| public | <strong>load()</strong> : <em>array Loaded configuration</em><br /><em>Load and return an array containing configuration.</em> |

*This class extends [\queasy\config\loader\AbstractLoader](#class-queasyconfigloaderabstractloader-abstract)*

*This class implements [\queasy\config\loader\LoaderInterface](#interface-queasyconfigloaderloaderinterface)*

