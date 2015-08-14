# ArrayObject::unique()

Removes duplicate values from an array.

## Function description

```php
public ArrayObject ArrayObject::unique ( [ int $sort_flags = SORT_STRING ] )
```

## Parameters

* **sort_flags**<br>
The optional second parameter **sort_flags** may be used to modify the sorting behavior.
    - `SORT_REGULAR` - compare items normally (don’t change types)
    - `SORT_NUMERIC` - compare items numerically
    - `SORT_STRING` - compare items as strings
    - `SORT_LOCALE_STRING` - compare items as strings, based on the current locale.

## Return value

Returns an array object without duplicate values.

## Exceptions

A `RuntimeException` is thrown when a forced string conversion occurs.

## Notes

Note that keys are preserved. `unique()` sorts the values treated as string at first, then will keep the first key encountered for every value, and ignore all following keys. It does not mean that the key of the first related value from the unsorted array will be kept. 

Two elements are considered equal if and only if `(string) $elem1 === (string) $elem2` i.e. when the string representation is the same, the first element will be used. 

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["a" => "green", "red", "b" => "green", "blue", "red"]);
print_r((array) $xarray->unique());
```
```
Array
(
    [a] => green
    [0] => red
    [1] => blue
)
```
* `unique()` and types
```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject([4, "4", "3", 4, 3, "3"]);
var_dump((array) $xarray->unique());
```
```
array(2) {
  [0] => int(4)
  [2] => string(1) "3"
}
```