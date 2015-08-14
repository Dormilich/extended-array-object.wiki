# ArrayObject::rand()

Picks one or more random entries out of an array, and returns them.

## Function description

```php
public ArrayObject ArrayObject::rand ( int $num = 1 )
```

## Parameters

* **num**<br>
Specifies how many entries should be picked. It must be a value between 1 and the array length.

## Return value

Returns an array object of the selected entries.

## Exceptions

Throws an `InvalidArgumentException` when **num** is not a valid length specifier.

## Notes

In contrast to `array_rand()` this method always returns an array object containing the random key/value pairs.

In case you need only the keys: 

    $xarray->rand(3)->keys()

And if you want the key directly:

    $xarray->rand()->keys()->pop()

It is left as an exercise to the dear reader to prove/refute that getting random values via `array_rand()` is easier than that. See also [array_rand() example](http://php.net/manual/en/function.array-rand.php#example-5233)

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["Neo", "Morpheus", "Trinity", "Cypher", "Tank"]);
print_r((array) $xarray->rand(2));
```
