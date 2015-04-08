# ArrayObject::kdiff()

Compares the array against one or more other arrays and returns the elements in the array whose keys are not present in any of the other arrays. 

## Function description

    public ArrayObject ArrayObject::kdiff ( mixed $input1 [ , mixed $... ] [ , callable $cmp_func ] )

## Parameters

* **input**<br>
Initial array or ArrayObject to compare against.

* **...**<br>
Variable list of arrays or ArrayObjects to compare against.

* **cmp_func** `int function ($key1, $key2)`<br>
An optional callback that compares the array keys.<br>
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second.

## Return value

Returns an array containing all the entries from the array whose keys are not present in any of the other arrays.

## Exceptions

Throws a `RuntimeException` if no value to compare against is found.

Throws a `RuntimeException` if the input cannot be converted to a valid array.

## Notes

If **input** is not an _array_, _ArrayObject_ or _Iterator_, it will be converted to a string and used as array key.

# ArrayObject::xkdiff()

Compares the input against the array object and returns the elements in the input whose keys are not present in the array object. This is the reverse method to _ArrayObject::kdiff()_.

## Function description

    public ArrayObject ArrayObject::xkdiff ( mixed $input [ , callable $cmp_func ] )

## Parameters

* **input**<br>
Initial array or ArrayObject to compare against.

* **cmp_func** `int function ($key1, $key2)`<br>
An optional callback that compares the array keys.<br>
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second.

## Return value

Returns an array object containing all the entries from the input that have no keys present in the array object.

## Exceptions

Throws a `RuntimeException` if no value to compare from is found.

## Notes

This method is useful when you are processing data in a chain and need to diff a single input array against the (intermediary) processing result.

# Examples

* using `kdiff()`
```php
use Dormilich\Core\ArrayObject;

$xarray1 = new ArrayObject(['blue'  => 1, 'red'  => 2, 'green'  => 3, 'purple' => 4]);
$xarray2 = new ArrayObject(['green' => 5, 'blue' => 6, 'yellow' => 7, 'cyan'   => 8]);

print_r((array) $xarray1->kdiff($xarray2));
```
```
Array
(
    [red]    => 2
    [purple] => 4
)
```
* using `kdiff()` with a comparison function
```php
use Dormilich\Core\ArrayObject;

$xarray1 = new ArrayObject(['blue'  => 1, 'red'  => 2, 'green'  => 3, 'purple' => 4]);
$xarray2 = new ArrayObject(['green' => 5, 'blue' => 6, 'yellow' => 7, 'cyan'   => 8]);

$result = $xarray1->kdiff($xarray2, function ($a, $b) {
	$la = strlen((string) $a);
	$lb = strlen((string) $b);

	if ($la === $lb) {
		return 0;
	} elseif ($la > $lb) {
		return 1;
	} else {
		return -1;
	}
});

print_r((array) $result);
```
```
Array
(
    [red] => 2
)
```