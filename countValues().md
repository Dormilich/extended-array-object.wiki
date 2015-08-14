# ArrayObject::countValues()

Returns an array using the values of the array as keys and their frequency in the array as values.

## Function description

```php
public ArrayObject ArrayObject::countValues ()
```

## Parameters

This method does not accept parameters.

## Return value

Returns an associative array of values from the array object as keys and their count as value.

## Exceptions

Throws a `RuntimeException` if a value is found that is not a string or an integer.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject([1, "hello", 1, "world", "hello"]);
print_r((array) $xarray->countValues());
```
```
Array
(
    [1]     => 2
    [hello] => 2
    [world] => 1
)
```