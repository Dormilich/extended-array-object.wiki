# ArrayObject::splice()

Removes the elements designated by offset and length from the array object, and replaces them with the elements of the replacement array, if supplied. 

## Function description

```php
public ArrayObject ArrayObject::splice ( int $offset [ , int $length [, mixed $replacement ]] )
```

## Parameters

* **offset**<br>
If offset is positive then the start of removed portion is at that offset from the beginning of the array. If offset is negative then it starts that far from the end of the array.

* **length**<br>
If length is omitted, removes everything from offset to the end of the array. If length is specified and is positive, then that many elements will be removed. If length is specified and is negative then the end of the removed portion will be that many elements from the end of the array. 

* **replacement**<br>
If a **replacement** array is specified, then the removed elements are replaced with elements from this array. If **replacement** is not an array, it will be typecast to one. If **offset** and **length** are such that nothing is removed, then the elements from the **replacement** array are inserted in the place specified by the offset. 

## Return value

Returns an array object consisting of the extracted elements. 

## Exceptions

Throws a `RuntimeException` if too many arguments are passed.

## Notes

- Numeric keys in the array object are not preserved.
- All keys in the **replacement** array are not preserved.

## Examples

* without **length** parameter
```php
$xarray = new ArrayObject(["red", "green", "blue", "yellow"]);

print_r((array) $xarray->splice(2));
print_r((array) $xarray);
```
```
Array
(
    [0] => blue
    [1] => yellow
)
Array
(
    [0] => red
    [1] => green
)
```
* using two array positions
```php
$xarray = new ArrayObject(["red", "green", "blue", "yellow"]);

print_r((array) $xarray->splice(1, -1));
print_r((array) $xarray);
```
```
Array
(
    [0] => green
    [1] => blue
)
Array
(
    [0] => red
    [1] => yellow
)
```
* replacing with a single value
```php
$xarray = new ArrayObject(["red", "green", "blue", "yellow"]);

print_r((array) $xarray->splice(1, count($xarray), "orange"));
print_r((array) $xarray);
```
```
Array
(
    [0] => green
    [1] => blue
    [2] => yellow
)
Array
(
    [0] => red
    [1] => orange
)
```
* inserting an array
```php
$xarray = new ArrayObject(["red", "green", "blue", "yellow"]);

print_r((array) $xarray->splice(-1, 1, ["black", "maroon"]));
print_r((array) $xarray);
```
```
Array
(
    [0] => yellow
)
Array
(
    [0] => red
    [1] => green
    [2] => blue
    [3] => black
    [4] => maroon
)
```
* inserting array values
```php
$xarray = new ArrayObject(["red", "green", "blue", "yellow"]);
$xarray->splice(3, 0, "purple");

print_r((array) $xarray);
```
```
Array
(
    [0] => red
    [1] => green
    [2] => blue
    [3] => purple
    [4] => yellow
)
```
