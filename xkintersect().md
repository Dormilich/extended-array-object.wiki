# ArrayObject::xkintersect()

Compares the input against the array object and returns the elements in the input whose keys are present in the array object. This is the reverse method to _ArrayObject::kintersect()_.

## Function description

```php
public ArrayObject ArrayObject::xkintersect ( mixed $input [ , callable $cmp_func ] )
```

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


## Notes

While it looks as if `kintersect()` and `xkintersect()` should return the same that only holds true for the keys, but not for the values.

Since the method first look whether a comparison callback is found it may happen that an array or value is unintentionally interpreted as callback. To prevent that wrap **input** into an ArrayObject.

## Examples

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