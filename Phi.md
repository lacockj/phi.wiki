# Phi.php

## Methods

### __construct

Create a new instance of Phi, optionally passing the path to a Phi configuration file. Like all file path names in Phi, the path is relative to the `$_SERVER('DOCUMENT_ROOT']`.

_Signature_
```php
__construct ([ string $configFile = null ])
```

_Example Usage_
```php
$phi = new \Phi( "../etc/phi.ini" );
```

---

### __get

Access Phi subclasses as object properties. All subclasses in the Phi namespace are "magically" intantiated when they are accessed as a Phi class property.

_Signature_
```php
mixed __get ( string $name )
```

_Example Usages_
```php
$request = $phi->request;
$response = $phi->response;
if ( $phi->request->isXHR() ) ...
```

---

### congifure

Configuration is normally done when Phi is instantiated, but can be done later with a separate call to `configure`.

_Signature_
```php
null configure ([ string $configFile = null ])
```

_Example Usage_
```php
$phi = new \Phi();
...
$phi->configure( "../etc/phi.ini" );
```

---

### addAutoloadDir

Add another directory in which to look for classes. For autoloading to work properly, PHP class files must have the same name as their classes. Classes in a namespace must all be in a subfolder named after the namespace. Learn more in the PHP Manual on [spl_autoload_register][PHP Manual spl_autoload_register].

_Signature_
```php
null addAutoloadDir ( string $dirname[, bool $toFront = false ])
```

_Example Usage_
```php
$phi->addAutoloadDir( "/lib/php/classes" );
```

[PHP Manual spl_autoload_register]: https://secure.php.net/manual/en/function.spl-autoload-register.php