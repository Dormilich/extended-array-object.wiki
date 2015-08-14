# ArrayObject::merge()

Replaces the values of the array object with values having the same keys in each of the following arrays. If a key from the array object exists in the passed array, its value will be replaced by the value from the passed array. If the key exists in the passed array, and not the array object, it will be created in the array object. If a key only exists in the array object, it will be left as is. If several arrays are passed for replacement, they will be processed in order, the later arrays overwriting the previous values.

## Function description

```php
public ArrayObject ArrayObject::merge ( mixed $input1 [ , mixed $... ] )
```

## Parameters

* **input**<br>
Initial array, ArrayObject, or any other value that can be cast to an array.

* **...**<br>
Variable list of values to merge.

## Return value

The merged array object.

## Exceptions

Throws a `LogicException` if an error occurs.

## Notes

Internally this method uses `array_replace()` which may return `NULL` on error but I haven’t found an example case for that yet.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray1 = new ArrayObject(["orange", "banana", "apple", "raspberry"]);
$xarray2 = new ArrayObject([0 => "pineapple", 4 => "cherry"]);

print_r((array) $xarray1->merge($xarray2, [0 => "grape"]));
```
```
Array
(
    [0] => grape
    [1] => banana
    [2] => apple
    [3] => raspberry
    [4] => cherry
)
```
