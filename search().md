# ArrayObject::search()

Searches the array for a given value and returns the corresponding key if successful.

## Function description

```php
public mixed ArrayObject::search ( mixed $search_value [ , bool $strict = false ] )
```

## Parameters

* **search_value**<br>
The searched value. If search_value is a string, the comparison is done in a case-sensitive manner.

* **strict**<br>
If this parameter is set to `TRUE` then the _search()_ method will search for identical elements in the array. This means it will also check the types of the **search_value** in the array, and objects must be the same instance. You can also use `ArrayInterface::COMPARE_STRICT` and `ArrayInterface::COMPARE_LOOSE` to make your code self-explaining.

## Return value

Returns the key for **search_value** if it is found in the array, `FALSE` otherwise.

## Exceptions

There are no exceptions to be thrown.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject([0 => 'blue', 1 => 'red', 2 => 'green', 3 => 'red']);
echo $xarray->search("red");
```
```
1
```