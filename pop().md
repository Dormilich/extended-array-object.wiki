# ArrayObject::pop()

Pops and returns the last value in the array object, shortening it by one element. 

## Function description

```php
public ArrayObject ArrayObject::pop ()
```

## Parameters

This method does not accept parameters.

## Return value

Returns the last value in the array object. If the array is empty, `NULL` will be returned.

## Exceptions

There are no exceptions to be thrown.

## Notes

This methods returns the current instance of the array object.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["orange", "banana", "apple", "raspberry"]);
echo $xarray->pop();
print_r((array) $xarray);
```
```
raspberry

Array
(
    [0] => orange
    [1] => banana
    [2] => apple
)
```