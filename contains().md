# ArrayObject::contains()

Checks if a value exists in the array using loose comparison unless _strict_ is set.

## Function description

```php
public bool ArrayObject::contains( $needle [ , $strict = false ] )
```

## Parameters

* **needle**<br>
The value to search for.

* **strict**<br>
If the parameter **strict** is set to `TRUE` then _contains()_ will also check the types of the needle in the array object. You can also use `ArrayInterface::COMPARE_STRICT` and `ArrayInterface::COMPARE_LOOSE` to make your code self-explaining.

## Return value

Returns `TRUE` if needle is found in the array object, `FALSE` otherwise. 

## Exceptions

There are no exceptions to be thrown.

## Notes

If **needle** is a string, the comparison is done in a case-sensitive manner. 

## Examples

* Simple example:
```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["Mac", "NT", "Irix", "Linux"]);
if ($xarray->contains("Irix")) {
    echo "Got Irix";
}
if ($xarray->contains("mac")) {
    echo "Got mac";
}
```
```
Got Irix
```

* Example with strict check
```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(['1.10', 12.4, 1.13]);

if ($xarray->contains('12.4', true)) {
    echo "'12.4' found with strict check\n";
}

if ($xarray->contains(1.13, true)) {
    echo "1.13 found with strict check\n";
}
```
```
1.13 found with strict check
```
