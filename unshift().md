# ArrayObject::unshift()

Prepends passed elements to the front of the array. All numerical array keys will be modified to start counting from zero while literal keys won’t be touched.

## Function description

```php
public ArrayObject ArrayObject::unshift ( mixed $value1 [ , mixed $... ] )
```

## Parameters

* **value**<br>
First value to prepend.

* **...**<br>
Variable list of values to prepend.

## Return value

Returns the array object with the new values prepended.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["orange", "banana"]);
$xarray->unshift("apple", "raspberry");
print_r((array) $xarray);
```
```
Array
(
    [0] => apple
    [1] => raspberry
    [2] => orange
    [3] => banana
)
```