# ArrayObject::values()

Returns all the values from the array and indexes the array numerically.

## Function description

```php
public ArrayObject ArrayObject::values ()
```

## Parameters

This methods does not have parameters.

## Return value

The array object of the values.

## Exceptions

There are no exceptions to be thrown.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["size" => "XL", "color" => "gold"]);
print_r((array) $xarray->values());
```
```
Array
(
    [0] => XL
    [1] => gold
)
```