# ArrayObject::shift()

Shifts the first value of the array off and returns it, shortening the array by one element and moving everything down. All numerical array keys will be modified to start counting from zero while literal keys won’t be touched. 

## Function description

```php
public mixed ArrayObject::shift ()
```

## Parameters

This method has no parameters.

## Return value

Returns the shifted value, or `NULL` if the array is empty.

## Exceptions

There are no exceptions to be thrown.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["orange", "banana", "apple", "raspberry"]);
print_r($xarray->shift());
print_r((array) $xarray);
```
```
orange

Array
(
    [0] => banana
    [1] => apple
    [2] => raspberry
)
```

