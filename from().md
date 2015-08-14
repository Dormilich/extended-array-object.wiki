# ArrayObject::from()

Creates an new ArrayObject that is immediately available for chaining.

## Function description

```php
public static ArrayObject ArrayObject::from ( mixed $input [ , int $flags = 0 [ , string $iterator_class = 'ArrayIterator' ] ] )
```

## Parameters

* **input**<br>
An array or object.

* **flags**<br>
Flags to control the behaviour of the ArrayObject object. See `ArrayObject::setFlags()`[&#8627;](http://php.net/manual/en/arrayobject.setflags.php). 

* **iterator_class**<br>
Specify the class that will be used for iteration of the ArrayObject object. 

## Return value

Returns a new ArrayObject instance.

## Exceptions

Throws an `InvalidArgumentException` when:

- **input** is not an array or object
- **flags** is not an integer
- **iterator_class** is not an object that implements `Iterator`

## Examples

```php
use Dormilich\Core\ArrayObject;

$result = ArrayObject::from([1,2,3,4,5])
    ->map(function($num) {
        return 2 * $num;
    })
    // ...
;
```
