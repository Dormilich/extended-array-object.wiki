# ArrayObject::changeKeyCase()

Returns an array object with all string keys lowercased or uppercased.

## Function description

```php
public ArrayObject ArrayObject::changeKeyCase ( [ int $case = CASE_LOWER ] )
```

## Parameters

* **case** <br>
Either `CASE_UPPER` or `CASE_LOWER` (default)<br>
If an invalid value is provided, the method will fall back to `CASE_LOWER`

## Return value

Returns an array object with its keys lower- or uppercased.

## Exceptions

There are no exceptions to be thrown.

## Notes

If an array has indices that will be the same once run through this function (e.g. "keY" and "kEY"), the value that is later in the array will override other indices. 

This method supports multibyte (UTF-8) strings.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["FirSt" => 1, "SecOnd" => 4]);
print_r((array) $xarray->changeKeyCase(CASE_UPPER));
```
```
Array
(
    [FIRST] => 1
    [SECOND] => 4
)
```