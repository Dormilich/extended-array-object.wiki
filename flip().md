# ArrayObject::flip()

Exchanges all keys with their associated values in the array object.

## Function description

```php
public ArrayObject ArrayObject::flip ()
```

## Parameters

This method does not accept parameters.

## Return value

Returns the flipped array object.

## Exceptions

Throws a `RuntimeException` if the array failed to flip.

## Notes

If a value has several occurrences, the latest key will be used as its value, and all others will be lost. 

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["oranges", "apples", "pears"]);
print_r((array) $xarray->flip());
```
```
Array
(
    [oranges] => 0
    [apples] => 1
    [pears] => 2
)
```
* key collision
```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["a" => 1, "b" => 1, "c" => 2]);
print_r((array) $xarray->flip());
```
```
Array
(
    [1] => b
    [2] => c
)
```