# ArrayObject::concat()

Merges the elements of the array object with one or more arrays together so that the values of one are appended to the end of the previous one. For elements with the same string key, the later value overwrites the previous one. Numeric keys are reindexed in the resulting array object.

## Function description

```php
public ArrayObject ArrayObject::concat ( mixed $input1 [ , mixed $... ] )
```

## Parameters

* **input**<br>
Initial array, ArrayObject, or any other value that can be cast to an array.

* **...**<br>
Variable list of values to merge.

## Return value

The merged array object.

## Exceptions

There are no exceptions to be thrown.

## Notes

If you want to append array elements from the second array to the first array while not overwriting the elements from the first array and not re-indexing, use the `+` array union operator.

## Examples

* concatenating array objects
```php
use Dormilich\Core\ArrayObject;

$xarray1 = new ArrayObject(["color" => "red", 2, 4]);
$xarray2 = new ArrayObject(["a", "b", "color" => "green", "shape" => "trapezoid", 4]);

print_r((array) $xarray1->concat($xarray2));
```
```
Array
(
    [color] => green
    [0] => 2
    [1] => 4
    [2] => a
    [3] => b
    [shape] => trapezoid
    [4] => 4
)
```

* concatenating with multiple arrays
...