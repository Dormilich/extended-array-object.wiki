# ArrayObject::join()

Join the array object’s values with a string.

## Function description

```php
public string ArrayObject::join ( string $glue = '' )
```

## Parameters

* **glue**<br>
The string that joins the array values together. Defaults to an empty string.

## Return value

Returns a string containing a string representation of all the array elements in the same order, with the glue string between each element.

## Exceptions

Throws a `RuntimeException` if an unexpected string conversion occurs.

## Notes

If the array object is empty, _join()_ will return an empty string.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(['lastname', 'email', 'phone']);
echo $xarray->join(', ');
```
```
lastname, email, phone
```
* example with an unexpected string conversion
```php
use Dormilich\Core\ArrayObject;

try {
	$xarray = new ArrayObject(['lastname', ['email' => 'john.doe@example.com'], 'phone']);
	echo $xarray->join(', ');
}
catch (RuntimeException $exc) {
	echo $exc->getMessage();
}
```
```
Array to string conversion
```
