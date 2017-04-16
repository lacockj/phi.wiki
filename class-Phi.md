# Phi.php

**On this page**
* [Properties](#properties)
* [Methods](#methods)
  * [__construct](#phi__construct)
  * [__get](#phi__get)
  * [configure](#phiconfigure)
  * [addAutoloadDir](#phiaddautoloaddir)
  * [loadRoutes](#philoadroutes)
  * [run](#phirun)
  * [lastError](#philasterror)
  * [pathTo](#phipathto)
  * [strpop](#phistrpop)
  * [array_copy](#phiarray_copy)
  * [all_set](#phiall_set)
  * [log](#philog)
  * [log_json](#philog_json)
  * [fetch](#phifetch)
* [Notes and References](#notes-and-references)

## Properties

These properties are typically set from the configuration file, but can set directly if that is your preference.

number $SESSION_LIFE -- Duration a user session will persist (in seconds)

string $ROUTES_INI   -- Path/name of routes initialization files (relative to the document root)

## Methods

### Phi::__construct

Create a new instance of Phi, optionally passing the path to a Phi configuration file. Like all file path names in Phi, the path is relative to the `$_SERVER('DOCUMENT_ROOT']`.

_Signature_

```php
__construct ([ string $configFile ])
```

_Returns_

The newly-constructed Phi instance.

_Example Usage_

```php
$phi = new \Phi( "../etc/phi.ini" );
```

---

### Phi::__get

Access Phi subclasses as object properties. All subclasses in the Phi namespace are "magically" intantiated when they are accessed as a Phi class property.

_Signature_

```php
mixed __get ( string $name )
```

_Parameter_

`$name`

The name of the property to get.

_Returns_

The property value or object reference, or NULL if the property is not found.

_Example Usages_

```php
$request = $phi->request;
$response = $phi->response;
if ( $phi->request->isXHR() ) ...
```

---

### Phi::configure

Configuration is normally done when Phi is instantiated, but can be done later with a separate call to `configure`.

_Signature_

```php
null configure ([ string $configFile ])
```

_Parameter_

`$configFile`

The filename of the Phi configuration file to load, relative to the document root.

_Example Usage_

```php
$phi = new \Phi();
...
$phi->configure( "../etc/phi.ini" );
```

---

### Phi::addAutoloadDir

Add another directory in which to look for classes. For autoloading to work properly, PHP class files must have the same name as their classes. Classes in a namespace must all be in a subfolder named after the namespace. Learn more in the [PHP spl_autoload_register] manual.<sup>1</sup>

_Signature_

```php
null addAutoloadDir ( string $dirname[, bool $toFront = false ])
```

_Parameters_

`$dirname`

Directory name to add to the list the autoloader looks in for not-yet-loaded classes.

`$toFront`

Whether or not to add the new directory to the front of the list to be checked first. By default, new directories are added to the end of the list as the last place to look for class files.

_Example Usages_

```php
$phi->addAutoloadDir( "/lib/php/classes" );
$phi->addAutoloadDir( "/most/common/classes", true );
```

---

### Phi::loadRoutes

This method is a shortcut for the `Phi\Request::loadRoutes` method. It also creates a new instance of `Phi\Routes` in the current `Phi` object if one doesn't already exist.

_Signature_

```php
Phi\Request loadRoutes ([ string $routesIniFile ])
```

_Parameter_

`$routesIniFile`

Filename of the routes definition file to load, relative to the document root. If the `$routsIniFile` parameter is not provided, Phi will attempt to use the current Phi::ROUTES_INI setting defined in the Phi configuration file.

_Returns_

A reference to the Phi\Request object.

_Example Usages_

```php
$phiRequestObjectRef = $phi->loadRoutes( "../etc/routes.ini" );

$phi->loadRoutes( "../etc/routes.ini" )->run();
```

---

### Phi::run

This method is a shortcut for the `Phi\Request::run` method. It also creates a new instance of `Phi\Routes` in the current `Phi` object if one doesn't already exist, and attempts to load routes from the Phi::ROUTES_INI setting.

Attempting to execute `Phi::run` before any routes have been loaded will result in an error.

`Phi::run` will attempt to follow the request URI to one of the defined route endpoints, saving URI parameters along the way. Phi then calls that endpoint's handler, passing an array of URI parameters as the first argument, and the request input entity as the second argument if one exists.

`Phi::run` can also be used in testing by passing optional "mock" URI, method, and request input parameters.

_Signature_

```php
bool run ([ string $uri [, string $method [, mixed $input ]]])
```

_Parameters_

`$uri`

A mock request URI to run for testing.

`$method`

The mock request method (i.e. "GET", "POST", "PUT", "DELETE", "PATCH"). If a mock URI is provided without specifying a method, `GET` is assumed.

`$input`

The mock request input parameters, in associative array form.

_Returns_

True if the request URI/method combination was found in the defined route handlers.

_Example Usages_

```php
# Typical usage.
$phi->run();

# Check if route was found and executed.
if ( $phi->run() ) {
  $phi->log( "Executed request for " . $phi->request->method() . " " . $phi->request->uri() );
} else {
  $phi->log( "No route found for " . $phi->request->method() . " " . $phi->request->uri() );
}

# Mock a request for testing.
$phi->run( "/test" );
$phi->run( "/test", "POST", array( "example" => 1234 ) );
$phi->run( "/test/1234", "DELETE" );
```

---

### Phi::pathTo

Converts a relative path to the absolute path to a file, regardless of where the PHP script is that is asking for the file.

_Signature_
```php
string pathTo ( string $relativeFileName )
```

_Example Usage_
```php
$relativePathFilename = "../etc/alt-db.ini";
$absolutePathFilename = $phi->pathTo( $relativePathFilename );
# "/home/myusername/etc/alt-db.ini"
```

---

### Phi::strpop

Pulls a portion of a string off of the full string up to a specified delimiter,
returns the portion before the delimiter, **and removes it from the original**.
Handy for processing request headers. The default separator is a space " " character.

_Signature_
```php
string strpop ( string $str[, string $sep=" " ] )
```

| Parameter | Description |
| --------- | ----------- |
| $str      | The string to split. |

| Returns | Description |
| ------- | ----------- |
| {string} | The portion of the string before the first occurrence of the delimiter, or the whole string if the delimiter is not found. |

_Example Usage_
```php
$authorization = $phi->request->headers('Authorization');
# $authorization === "Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ=="

$authScheme = $phi->strpop( $authorization );
# $authScheme === "Basic"
# $authorization === "QWxhZGRpbjpvcGVuIHNlc2FtZQ=="

$credentials = base64_decode( $authorization );
# $credentials === "Aladdin:open sesame"

$username = $phi->strpop( $credentials, ":" );
$pass = $credentials;
# $username === "Aladdin"
# $pass === "open sesame"

```

---

### Phi::array_copy

Creates a deep copy of an array such that it is safe to modify the contents of either array without affecting the other.

_Signature_
```php
array array_copy ( array $original )
```

| Parameter | Description |
| --------- | ----------- |
| $original | The array to copy. |

| Returns | Description |
| ------- | ----------- |
| {array} | An independent copy of the original array. |

_Example Usage_
```php
$referencedArray = array( "a" => "apple", "b" => "banana" );
$original = array( &$referencedArray );
$copy = $phi->array_copy( $original );
$copy[0]["b"] = "berries";
# $original is still:  array( array( "a" => "apple", "b" => "banana" ) )
# $copy is now:        array( array( "a" => "apple", "b" => "berries" ) )
```

---

### Phi::all_set

Checks and array to see that all the specified keys exist and are not empty.
Handy for quickly making sure all the URI parameters you need are provided.

_Signature_
```php
mixed pathTo ( array $subject[, string $key1[, string $key2[ , ... ] ] ] )
```

| Parameter | Description |
| --------- | ----------- |
| $subject  | The array to check. |
| $key      | A key to verify.    |

| Returns | Description |
| ------- | ----------- |
| true    | All the specified keys exist within the subject array and are not empty. |
| false   | One or more keys are missing or their value is empty.                    |
| null    | The first parameter is not an array.                                     |

_Example Usage_
```php
if ( ! $phi->all_set( $uriParams, 'user_id', 'record_id', 'format' ) ) {
  $phi->response->no_content( 400, "Missing Request Parameters" );
}
```

---

### Phi::log

Logs a line of text to the debug log.

_Signature_
```php
null log ( string $text )
```

| Parameter | Description |
| --------- | ----------- |
| $text     | The text to add to the debug log. |

_Example Usage_
```php
$phi->log( "At step B the value is $value" );
```

---

### Phi::log_json

Logs a JSON-encodable object to the debug log.

_Signature_
```php
null log_json ( mixed $thing )
```

| Parameter | Description |
| --------- | ----------- |
| $thing    | A string, array, or Object implementing the JsonSerializable interface. |

_Example Usage_
```php
$foo = array(
  "alpha" => 123,
  "beta"  => "abc"
);
$phi->log_json( $foo );
```

---

### Phi::fetch

Fetch the contents of a resource by its URL.
Handy for interacting with third-party API.

_Signature_
```php
mixed fetch ( string $url[, array $headers] )
```

| Parameter | Description |
| --------- | ----------- |
| $url      | The URL of the resource to fetch, including protocol, host domain, path, file, etc. |
| $headers  | Optional. An associative array of headers to add to the request.                    |

| Returns | Description |
| ------- | ----------- |
| {string} | The response body.                                              |
| false    | Unable to use cURL or file_get_contents to access the resource. |

_Example Usage_
```php
$dataString = $phi->fetch( 'http://www.example.com/data.json?foo=bar', array(
  "Authorization"  => "Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==",
  "X-Access-Token" => "0123456789ABCDEF"
) );

# If fetching JSON, you will need to decode it.
$data = json_decode( $dataString, true );
```

---

## Notes and References

1. Class autoloading is accomplished with the [PHP spl_autoload_register] function. (PHP 5 >= 5.1.2, PHP 7)

---

[PHP spl_autoload_register]: https://secure.php.net/manual/en/function.spl-autoload-register.php
