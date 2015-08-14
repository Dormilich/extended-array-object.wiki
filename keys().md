# ArrayObject::keys()

Return all the keys or a subset of the keys of the array.

## Function description

```php
public ArrayObject ArrayObject::keys ( [ mixed $search_value [ , bool $strict = false ] ] )
```

## Parameters

* **search_value**<br>
If specified, then only keys containing this value are returned.

* **strict**<br>
Determines if strict comparison (===) should be used during the search. 

## Return value

Returns an array object of all the (specified) keys in the array.  

## Exceptions

There are no exceptions to be thrown.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject([0 => 100, "color" => "red"]);
print_r((array) $xarray->keys());
```
```
Array
(
    [0] => 0
    [1] => color
)
```
* example using a search value
```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["blue", "red", "green", "blue", "blue"]);
print_r((array) $xarray->keys("blue"));
```
```
Array
(
    [0] => 0
    [1] => 3
    [2] => 4
)
```