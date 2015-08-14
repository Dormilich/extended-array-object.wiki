# ArrayObject::slice()

Returns the sequence of elements from the array object as specified by the offset and length parameters.

## Function description

```php
public ArrayObject ArrayObject::slice ( int $offset [ , int $length = NULL [ , bool $preserve_keys = false ]] )
```

## Parameters

* **offset**<br>
If offset is non-negative, the sequence will start at that offset in the array. If offset is negative, the sequence will start that far from the end of the array.

* **length**<br>
If length is given and is positive, then the sequence will have up to that many elements in it. If the array is shorter than the length, then only the available array elements will be present. If length is given and is negative then the sequence will stop that many elements from the end of the array. If it is omitted, then the sequence will have everything from offset up until the end of the array.

* **preserve_keys**<br>
`slice()` will reorder and reset the numeric array indices by default. You can change this behaviour by setting **preserve_keys** to TRUE. You can also use `ArrayInterface::PRESERVE_KEYS` and `ArrayInterface::IGNORE_KEYS` to make your code self-explaining.

## Return value

Returns the slice.

## Exceptions

There are no exceptions to be thrown.

## Notes

`slice()` does not modify the original array object.

## Examples

* `slice()` examples
```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["a", "b", "c", "d", "e"]);

print_r((array) $xarray->slice(2));
print_r((array) $xarray->slice(-2, 1));
print_r((array) $xarray->slice(0, 3));
```
```
Array
(
    [0] => c
    [1] => d
    [2] => e
)
Array
(
    [0] => d
)
Array
(
    [0] => a
    [1] => b
    [2] => c
)
```
* `slice()` using **preserve_keys**
```php
use Dormilich\Core\ArrayObject;
use Dormilich\Core\ArrayInterface;

$xarray = new ArrayObject(["a", "b", "c", "d", "e"]);

print_r((array) $xarray->slice(2, -1));
print_r((array) $xarray->slice(2, -1, ArrayInterface::PRESERVE_KEYS));
```
```
Array
(
    [0] => c
    [1] => d
)
Array
(
    [2] => c
    [3] => d
)
```
