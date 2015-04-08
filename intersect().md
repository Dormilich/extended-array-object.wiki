# ArrayObject::intersect()

Returns an array containing all the values of the array that are present in all the arguments. Note that keys are preserved.

## Function description

    public ArrayObject ArrayObject::intersect ( mixed $input1 [ , mixed $... ] [ , callable $cmp_func ] )

## Parameters

* **input**<br>
Initial array or ArrayObject to compare against.

* **...**<br>
Variable list of arrays or ArrayObjects to compare against.

* **cmp_func** `int function ($value1, $value2)`<br>
An optional callback that compares the array values.
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second.

## Return value

Returns an array containing all the entries from the array object that are present in all of the other inputs.

## Exceptions

Throws a `RuntimeException` if no value to compare against is found.

# ArrayObject::xintersect()

Compares the input against the array object and returns the elements in the input whose values are present in the array object. This is the reverse method to _ArrayObject::intersect()_.

## Function description

    public ArrayObject ArrayObject::xintersect ( mixed $input [ , callable $cmp_func ] )

## Parameters

* **input**<br>
Array or ArrayObject to compare against.

* **cmp_func** `int function ($value1, $value2)`<br>
An optional callback that compares the array values.
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second.

## Return value

Returns an array containing the entries from the input that are present in the array object.

## Exceptions

Throws a `RuntimeException` if no value to compare against is found.

# Notes

There can only as many array elements in the result as the shortest array’s length, even if the callback would allow more.

Two elements are considered equal if and only if `(string) $elem1 === (string) $elem2`. In words: when the string representation is the same. 

While it looks as if `intersect()` and `xintersect()` should return the same that only holds true for the values, but not for the keys.

Since the methods first look whether a comparison callback is found it may happen that an array or value is unintentionally interpreted as callback. To prevent that wrap your (last) value into an ArrayObject.

# Examples

* `intersect()` example
```php
use Dormilich\Core\ArrayObject;

$xarray1 = new ArrayObject(["a" => "green", "red", "blue"]);
$xarray2 = new ArrayObject(["b" => "green", "yellow", "red"]);

print_r((array) $xarray1->intersect($xarray2));
```
```
Array
(
    [a] => green
    [0] => red
)
```
* `xintersect()` example
```php
use Dormilich\Core\ArrayObject;

$xarray1 = new ArrayObject(["a" => "green", "red", "blue"]);
$xarray2 = new ArrayObject(["b" => "green", "yellow", "red"]);

print_r((array) $xarray1->xintersect($xarray2));
```
```
Array
(
    [b] => green
    [1] => red
)
```