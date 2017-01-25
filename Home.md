# &phi;
Welcome to the Phi wiki!


**On this page**
* [Installation](#installation)
* [Configuration](#configuration)
* [Routing](#routing)
* [Notes and References](#notes-and-references)

---

## Installation

1. [Download Phi](https://github.com/lacockj/phi/archive/master.zip).
2. Place the `Phi` folder somewhere accessible to your web server.
  * For example, in the `public_html/lib` folder.
3. Include Phi in your PHP script.
```php
require( '/lib/Phi/Phi.php' );
```

---

## Configuration

1. Create an initialization file.<sup>1</sup>
  * You can put this file anywhere, but I recommend keeping all your `.ini` files outside the public_html folder, hidden from prying eyes.
  * I saved mine as `phi.ini` in the `etc` folder.
2. Load the `.ini` file in your PHP script after including the Phi library.

Example of loading and configuring Phi:
```php
require( '/lib/Phi/Phi.php' );
$phi = new \Phi('../etc/phi.ini');
```

Example Phi initialization file:
```php
AUTOLOAD_DIR = /php-classes
ROUTES_INI = /../etc/phi-routes.ini
SESSION_LIFE = 28800

[DB_CONFIG]
HOST = localhost
USER = demo_user
PASS = demo_pass
NAME = demo_db

[AUTH_CONFIG]
DB[HOST] = localhost
DB[USER] = auth_user
DB[PASS] = auth_pass
DB[NAME] = auth_db
TABLE[NAME] = users
TABLE[USER] = id
TABLE[PASS] = pass
```

Phi currently has five configurable options: `AUTOLOAD_DIR`, `ROUTES_INI`, `SESSION_LIFE`, `DB_CONFIG`, and `AUTH_CONFIG`. Any other options set in the Phi `.ini` file will be silently ignored.

### AUTOLOAD_DIR

The directory in which to look for not-yet-loaded classes.<sup>2</sup>

Phi will "lazy-load" classes, meaning you don't need to `include` or `require` all potentially needed classes every time someone makes an HTTP request. It only loads those classes that are actually used, right before they are called for the first time.

Specify a single class directory like so:
```php
AUTOLOAD_DIR = /lib/primary-classes
```

Have classes in more than one directory? No problem! Load an array of directories.
```php
AUTOLOAD_DIR[] = /lib/primary-classes
AUTOLOAD_DIR[] = /php/classes/auxiliary-classes
AUTOLOAD_DIR[] = /../etc/rarely-used-classes
```
Place the files for classes that don't have a namespace directly in one of the "autoload" directories. For classes that are under a namespace, name subdirectories after namespaces, and save classes within a namespace in that namespace directory.

For example, let's say we have four classes in four files, and our `AUTOLOAD_DIR = /lib/classes`

First Lines of the Class Definitions:
```
<?php class Alpha { ...
<?php class Beta { ...
<?php namespace Fruit; class Apple { ...
<?php namespace Fruit; class Orange { ...
```

Directory Structure:
```
lib/
  classes/
    Alpha.php
    Beta.php
    Fruit/
      Apple.php
      Orange.php
```

Without needing to `include` any files, create a new instance of one of these classes like so:
```php
$apple = new \Fruit\Apple( $color );
```

Because the class is named `\Fruit\Apple`, the autoloader will look in the `/lib/classes/Fruit` directory for a file named `Apple.php`.

### ROUTES_INI

Set this option to identify the path and name of the routes initialization file, relative to the public HTML document root. For example, if you keep your `routes.ini` file in the `etc` folder outside of `public_html`, your setting would look like...
```
ROUTES_INI = /../etc/routes.ini
```

What to put in the routes file will be covered in the section on [Routing](#routing).

### SESSION_LIFE

How long to keep a visitor's session data, in seconds.

Note: This is _not_ a good way to track how long someone can remain logged in because every time they make a request the timer is reset.

### DB_CONFIG

This optional configuration section sets the login credentials for the primary database to be used in your Phi-powered methods. If you don't need a database, leave this section out. If you need more than one database, you can initialize additional databases manually.

While I recommend keeping all `.ini` files outside the `public_html` folder, this is _critically_ important when you include database credentials. Allowing public access to the `.ini` file is tantamount to allowing public access to your entire database.


### AUTH_CONFIG

This optional configuration section identifies the table, and username and hashed-password fields in that table for use in HTTP authentication. Also, should you keep your authentication table in its own database, you can identify the database login credentials, too.

---

## Routing

Whether you are developing an application program interface (API), or want to provide dynamic content in your web pages based on the requested URL, routing is your friend. Process any number of request patterns through just a few, or even one, central scripts.

Since you're still reading this, I assume you're using PHP, most likely running on Apache or Nginx. To set up routing, you will need to configure four files: the `.htaccess` file, the starting PHP script, the Phi `.ini` file, and a routes `.ini` file.

For this example, let's say we want to route all API requests through a single PHP script, but leave the rest of the website alone.

1. Create a `.htaccess` file in your `public_html` directory.<sup>3</sup>
  * Configure your `.htaccess` to trap incoming requests that match the desired URL pattern(s).
2. Create your primary PHP script, the one that incomming HTTP requests will be sent to.
  * Let's call it `api.php`
  * Follow the [Installation](#installation) and [Configuration](#configuration) notes above.
3. Update the Phi `.ini` file to load the appropriate routes `.ini` file.
  * For this example, I'm going to name the routes file `api-routes.ini`.
4. Create the route definitions `.ini` file.<sup>4</sup>
  * Each line has two parts, the URL pattern on the left, and a "handler" function or class method on the right.

_The URI Pattern_
* A URI path is divided into nodes by slashes `/`.
* Named URI nodes start with letters and numbers.
* Resource identifiers within the URI pattern start with an `@` followed by the name of the URI parameter in which to save it.
* By default, Phi thinks the route pattern is an HTTP GET request.
* To specify a different HTTP method, add it in square brackets `[ ]` after the URL pattern.
* If a route handler is meant to allow all HTTP methods, add `[*]` to the end of the URL pattern.

_The Handler_
* Must be a defined function or class method
  * Functions look like `getFruitList`
  * Static class methods look like `Fruit::getList`
  * Classes that need a new instance first look like `Fruit->getList`
* Functions and static class methods are called with three parameters:
  * The currently running instance of Phi
  * An associative array of URI parameters
  * An associative array of input fields
  * Example Function: `getListOfFruit( $phiObject, $uriParameters, $data );`
  * Example Static Class Method: `Fruit::getList( $phiObject, $uriParameters, $queryOrPostFields );`
* Class instance methods take two steps
  * First, the class is instantiated, with the currently running Phi as a parameter
    * $fruitObject = new Fruit( $phiObject );
  * Then the class instance method is called with two parameters:
    * An associative array of URI parameters
    * An associative array of input fields
    * Example: `$fruitObject->getList( $uriParameters, $data );`
* Note: The request entity's "data" content depends on the type of request.
  * `Content-Type: "application/json"`: The JSON content decoded into a PHP associative array
  * `GET`: The URI query parameters; the contents of `$_GET`
  * `POST`: The posted fields and values; the contents of `$_POST`
  * Default: The contents of `$_REQUEST`

**Example File Structure**
```
etc/
  api-routes.ini
  phi.ini
public_html/
  .htaccess
  api.php
  lib/
    classes/
      Fruit.php
      Test.php
    Phi/
      Phi.php
      ...
```

**.htaccess**<sup>3</sup>
```
# Use mod_rewrite
RewriteEngine on
RewriteBase /

# API request? Use router.
RewriteRule ^/?api/ /api.php [L]
```

**api.php**
```php
require( '/lib/Phi/Phi.php' );
$phi = new \Phi('../etc/phi.ini');
```

**phi.ini**
```
AUTOLOAD_DIR = /lib/classes
ROUTES_INI = /../etc/api-routes.ini
```

**api-routes.ini**<sup>4</sup>
```
/api/tests/connection = Test::getConnectionStatus
/api/fruit = Fruit->getList
/api/fruit[POST] = Fruit->addNew
/api/fruit/@id = Fruit->getOne
/api/fruit/@id[POST] = Fruit->updateOne
/api/fruit/@uid[DELETE] = Users->deleteOne
```

_Example Walkthrough_

Request:
```
POST /api/fruit/apple
tasty=true
colors[]=red
colors[]=green
colors[]=yellow
```

Phi reads the routes and determines this request should be sent to the `Fruit->addNew` class method.
A new instance of `Fruit` is created:
```php
$fruit = new \Fruit( $phi );
```
The URI parameters will be:
```php
$uriParams = array( "id" => "apple" );
```
The POST data will be:
```php
$data = array(
  "tasty" => "true",
  "colors" => array( "red", "green", "yellow" )
);
```
The class method will be called:
```php
$fruit->update( $uriParams, $data );
```

Here's how you might define your `Fruit` class to work with Phi:
```php
<?php class Fruit {

  protected $phi;

  public function __construct ( \Phi $phi )
  {
    $this->phi = $phi;
  }

  public function update ( $params, $input )
  {
    $typeOfFruit = $params['id'];
    if ( array_key_exists( "tasty", $input ) )
    ...
  }

  ...
```

---

## Notes and References

Phi endeavors to be the perfect balance between the speed of using core PHP functions, and the convenience of using class methods that already include common best-practices techniques.

1. Phi's `.ini` files are designed to be compatible with the [PHP parse_ini_file] function. (PHP 4, PHP 5, PHP 7)
2. Class autoloading is accomplished with the [PHP spl_autoload_register] function. (PHP 5 >= 5.1.2, PHP 7)
3. The `.htaccess` files can do much more than what we're using it for, read more in an [htaccess guide].
4. For some guidance on writing good APIs, follow these [REST API Quick Tips].

---

[PHP parse_ini_file]: http://php.net/manual/en/function.parse-ini-file.php
[PHP spl_autoload_register]: http://php.net/manual/en/function.spl-autoload-register.php
[htaccess guide]: http://www.htaccess-guide.com/
[REST API Quick Tips]: http://www.restapitutorial.com/lessons/restquicktips.html