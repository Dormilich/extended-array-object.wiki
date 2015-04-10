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

Since the method first looks for comparison callbacks and the compare flag, it may happen that an array or value is unintentionally interpreted as callback. To prevent that wrap **input** into an ArrayObject.
