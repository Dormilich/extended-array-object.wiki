# ArrayObject::replace()

Replaces the values of the array with values having the same keys in each of the following arrays. If a key from the first array exists in the second array, its value will be replaced by the value from the second array. If a key only exists in the first array, it will be left as is. If several arrays are passed for replacement, they will be processed in order, the later arrays overwriting the previous values.

## Function description

    public ArrayObject ArrayObject::replace ( mixed $input1 [ , mixed $... ] )

## Parameters

* **input**<br>
Initial array or ArrayObject.

* **...**<br>
Variable list of values for replacement.

## Return value

Returns an array objects with its values replaced.

## Exceptions

Throws a `RuntimeException` if an error occurs.

## Notes

If **input** is not an array or ArrayObject it will be cast to an array, which will then replace the value at index 0. 

In contrast to `array_replace()` this method does not append any elements.

## Examples

```
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["orange", "banana", "apple", "raspberry"]);
print_r((array) $xarray->replace([1 => "pineapple", 6 => "cherry"]));
```
```
Array
(
    [0] => orange
    [1] => pineapple
    [2] => apple
    [3] => raspberry
)
```

## ToDo

- fix exception class
- consider only allowing arrays or ArrayObjects, but that would not be forward compatible