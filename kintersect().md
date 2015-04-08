# ArrayObject::kintersect()

Compares the array against one or more other arrays and returns the elements in the array whose keys are present in all of the other arrays.

## Function description

    public ArrayObject ArrayObject::kintersect ( mixed $input1 [ , mixed $... ] [ , callable $cmp_func ] )

## Parameters

* **input**<br>
Initial array or ArrayObject to compare against.

* **...**<br>
Variable list of arrays or ArrayObjects to compare against.

* **cmp_func** `int function ($key1, $key2)`
An optional callback that compares the array keys.
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second.

## Return value

Returns an array containing all the entries from the array that are present in all of the other arrays.

## Exceptions

Throws a `RuntimeException` if no value to compare against is found.

Throws a `RuntimeException` if the input cannot be converted to array keys.

# ArrayObject::xkintersect()

Compares the input against the array object and returns the elements in the input whose keys are present in the array object. This is the reverse method to _ArrayObject::kintersect()_.

## Function description

    public ArrayObject ArrayObject::xkintersect ( mixed $input1 [ , callable $cmp_func ] )

## Parameters

* **input**<br>
Initial array or ArrayObject to compare against.

* **cmp_func** `int function ($key1, $key2)`
An optional callback that compares the array keys.
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second.

## Return value

Returns an array containing all the entries from the input that are present in the array object.

## Exceptions

Throws a `RuntimeException` if no value to compare against is found.

# Examples

* `kintersect()`
```php
use Dormilich\Core\ArrayObject;

$xarray1 = new ArrayObject(['blue'  => 1, 'red'  => 2, 'green'  => 3, 'purple' => 4]);
$xarray2 = new ArrayObject(['green' => 5, 'blue' => 6, 'yellow' => 7, 'cyan'   => 8]);

print_r((array) $xarray1->kintersect($xarray2));
```
```
Array
(
    [blue] => 1
    [green] => 3
)
```
* use of `xkintersect()` inside the `replace()` method
```php
// array_replace() would append the extra elements, 
// so these need to be removed first
$xargs    = new self(func_get_args());
$arg_list = $xargs
	->map(function ($arg) {
		return $this->xkintersect($arg)->getArrayCopy();
	})
	->filter('count')
	->unshift($this->getArrayCopy())
;
```



