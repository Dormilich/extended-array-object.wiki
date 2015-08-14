# ArrayObject::xdiff()

Compares the input against the array object and returns the elements in the input whose values are not present in the array object. This is the reverse method to _ArrayObject::diff()_.

## Function description

```php
public ArrayObject ArrayObject::xdiff ( mixed $input [ , callable $cmp_func ] )
```

## Parameters

* **input**<br>
Array or ArrayObject to compare.

* **cmp_func** `int function ($value1, $value2)`<br>
An optional callback that compares the array values.<br>
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second. 

## Return value

Returns an array containing all the entries from the input that are not present in the array object.

## Exceptions

Throws a `RuntimeException` if no value to compare from is found.

## Notes

This method is useful when you are processing data in a chain and need to diff a single input array against the (intermediary) processing result.

Since the method first looks for a comparison callback, it may happen that an array or value is unintentionally interpreted as callback. To prevent that wrap **input** into an ArrayObject.
