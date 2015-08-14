# ArrayObject::push()

Push one or more elements onto the end of the array object.

## Function description

```php
public ArrayObject ArrayObject::push ( mixed $input1 [ , mixed $... ] )
```

## Parameters

* **input**<br>
First value to append to the array object.

* **...**<br>
Variable list of values to append.

## Return value

Returns the array object with the new values appended.

## Exceptions

There are no exceptions to be thrown.

## Notes

If you only want to append one element you can also use `$xarray[] = `.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["orange", "banana"]);
$xarray->push("apple", "raspberry");
print_r((array) $xarray);
```
```
Array
(
    [0] => orange
    [1] => banana
    [2] => apple
    [3] => raspberry
)
```
* appending a single element
```php
use Dormilich\Core\ArrayObject;

$xarray   = new ArrayObject(["orange", "banana"]);
$xarray[] = "apple";
print_r((array) $xarray);
```
```
Array
(
    [0] => orange
    [1] => banana
    [2] => apple
)
```
