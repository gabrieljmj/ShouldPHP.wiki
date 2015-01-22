## Index
* [Basic requirements](https://github.com/GabrielJMJ/ShouldPHP/wiki/Documentation#basic-requirements)
* [Instalation](https://github.com/GabrielJMJ/ShouldPHP/wiki/Documentation#insalation)
* [How it works?](https://github.com/GabrielJMJ/ShouldPHP/wiki/Documentation#how-it-works)
 * [Testing classes and objects](https://github.com/GabrielJMJ/ShouldPHP/wiki/Documentation#testing-classes-and-objects)
   * [be](https://github.com/GabrielJMJ/ShouldPHP/wiki/Documentation#be)
     * [equal](https://github.com/GabrielJMJ/ShouldPHP/wiki/Documentation#equal)
      * [instance](https://github.com/GabrielJMJ/ShouldPHP/wiki/Documentation#instance)
    * [have](https://github.com/GabrielJMJ/ShouldPHP/wiki/Documentation#have)
      * [theProperty](https://github.com/GabrielJMJ/ShouldPHP/wiki/Documentation#theproperty)

## Basic requirements
To use **ShouldPHP** you must have this requirements:
* PHP >= 5.5

## Instalation
You can install **ShouldPHP** via [Composer](https://getcomposer.org). If you don't know how to use Composer, enter in their [documentation](https://getcomposer.org/doc/) or read this good [intruduction/tutorial](http://code.tutsplus.com/tutorials/easy-package-management-with-composer--net-25530).
After that, put this package in your requirements:
```json
"gabrieljmj/shouldphp": "dev-dev"
```

## How it works?
The tests are written with a simple syntax, easy to understand, based in "*should*". Basically "*should be*" and "*should have*". You can test classes, objects, methods, methods arguments and properties.

### 1. Creating an ambient
Ambient in **ShouldPHP** are basically test suites. To create an standard ambient you have to instaciate the class ```Gabrieljmj\Should\Ambient\Ambient```. Like that, simply:
```php
use Gabrieljmj\Should\Ambient\Ambient;

$ambient = new Ambient('my_ambient');
```
### 2. Testing classes and objects
With it you can say what a class should be or should have. You can do that using the method ```theClass```of ```Ambient```.

#### be

##### equal
Tests if an object is equal another.
```php
$ambient->theClass($obj)->should->be->equal($obj2);
```

##### instance
Tests if a object is of the a class or has this class as one of its parents.
```php
$ambient->theClass('Foo')->should->be->instance('Bar');
```

#### have

##### theProperty
Tests if a class has certain property.
```php
$ambient->theClass('Foo')->should->have->theProperty('bar');
```

### Testing methods
Tests classes methods.

#### be

##### visible
Tests if the visibility is the same as the determined. Is recommended to use the constants of ```Gabrieljmj\Should\Options\Visibility```. Check it [here](https://github.com/GabrielJMJ/ShouldPHP/wiki/Documentation#constants).

```php
$ambient->theMethod('Foo', 'getName')->should->be->visible(Visibility::AS_PUBLIC); // "Foo" is class
```

##### Constants
| Constant | What means? |
| :------- | :---------- |
| ```Visibility::AS_PUBLIC``` | Public visibility |
| ```Visibility::AS_PROTECTED``` | Protected visibility |
| ```Visibility::AS_PRIVATE``` | Private visibility |

#### have

##### argumentsEqual
Tests if the arguments of the method are equal expected.
```php
$ambient->theMethod('Foo', 'setName')->should->have->argumentsEqual(['name']);
```

##### asReturn
Tests if the return of a method is equal expected.<br />
**Arguments:** ```asReturn($return, array $args[, $message = null]);```
```php
$ambient->theMethod('Foo', 'removeLetter')->should->have->asReturn('ambo is insane', ['R', 'Rambo is insane']);
```