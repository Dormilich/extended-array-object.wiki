# ArrayObject::shuffle()

Randomizes the order of the elements in the array object. 

## Function description

```php
public ArrayObject ArrayObject::shuffle ()
```

## Parameters

This method has no parameters.

## Return value

Returns the array object with the elements shuffled.

## Exceptions

Throws a ` RuntimeException` if the shuffling failed.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(range(1, 20));
print_r((array) $xarray->shuffle());
```
