# ArrayObject::diff()

Compares the array against one or more other arrays and returns the elements in the array whose values are not present in any of the other arrays.

## Function description

    public ArrayObject ArrayObject::diff( mixed $input1 [ , mixed $... ] [ , callable $cmp_func ] )

## Parameters

* **input**<br>
Initial array or ArrayObject to compare against.

* **...**<br>
Variable list of arrays or ArrayObjects to compare against.

* **cmp_func** `int function ($value1, $value2)`<br>
An optional callback that compares the array values.<br>
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second. 

## Return value

Returns an array containing all the entries from the array that are not present in any of the other arrays.

## Exceptions

Throws a `RuntimeException` if no value to compare against is found.

## Notes

Since the method first looks whether a comparison callback is found it may happen that an array or value is unintentionally interpreted as callback. To prevent that wrap your (last) value into an ArrayObject.

# ArrayObject::xdiff()

Compares the input against the array object and returns the elements in the input whose values are not present in the array object. This is the reverse method to _ArrayObject::diff()_.

## Function description

    public ArrayObject ArrayObject::xdiff( mixed $input [ , callable $cmp_func ] )

## Parameters

* **input**<br>
Array or ArrayObject to compare.

* **cmp_func** `int function ($value1, $value2)`<br>
An optional callback that compares the array values.<br>
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second. 

## Return value

Returns an array containing all the entries from the input that are not present in the array object.

## Exceptions

Throws a `RuntimeException` if no value to compare from is found.

## Notes

This method is useful when you are processing data in a chain and need to diff a single input array against the (intermediary) processing result.

# Examples

* using `diff()`
```
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["a" => "green", "red", "blue", "red"]);
print_r((array) $xarray->diff(["b" => "green", "yellow", "red"]));
```
```
Array
(
    [1] => blue
)
```
