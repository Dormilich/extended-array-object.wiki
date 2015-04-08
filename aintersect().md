# ArrayObject::aintersect()

Compares the array against one or more other arrays and returns the elements that are present in all of the other arrays using the keys and values for comparison.

## Function description

```
public ArrayObject ArrayObject::aintersect ( mixed $input1 [ , mixed $... ] )
```
```
public ArrayObject ArrayObject::aintersect ( mixed $input1 [ , mixed $... ] , callable $cmp_func , int $cmp_flag )
```
```
public ArrayObject ArrayObject::aintersect ( mixed $input1 [ , mixed $... ] , callable $value_cmp_func , callable $key_cmp_func )
```

## Parameters

* **input**<br>
Initial array or ArrayObject to compare against.

* **...**<br>
Variable list of arrays or ArrayObjects to compare against.

* **cmp_func** `int function ($a, $b)`<br>
An optional callback that compares the array values or keys.

* **cmp_flag**<br>
A flag to determine, whether **cpm_func** should be applied to the values or the keys. Must be either `ArrayInterface::COMPARE_VALUE` or `ArrayInterface::COMPARE_KEY`.

* **value_cmp_func** `int function ($value1, $value2)`<br>
An optional callback that compares the array values. It may be set to `NULL` to use the internal comparison function.

* **key_cmp_func** `int function ($key1, $key2)`<br>
An optional callback that compares the array keys. It may be set to `NULL` to use the internal comparison function.

## Return value

Returns an array containing all the entries from the array that are present in all of the other arrays.

## Exceptions

Throws a `RuntimeException` if no value to compare against is found.

## Notes

Since the method first looks for comparison callbacks and the compare flag, it may happen that an array or value is unintentionally interpreted as callback. To prevent that wrap your (last) value into an ArrayObject.

# ArrayObject::xaintersect()

Compares the input against the array object and returns the elements in the input whose keys and values are present in the array object. This is the reverse method to _ArrayObject::aintersect()_.

## Function description

```
public ArrayObject ArrayObject::xaintersect ( mixed $input )
```
```
public ArrayObject ArrayObject::xaintersect ( mixed $input , callable $cmp_func , int $cmp_flag )
```
```
public ArrayObject ArrayObject::xaintersect ( mixed $input , callable $value_cmp_func , callable $key_cmp_func )
```

## Parameters

* **input**<br>
Initial array or ArrayObject to compare against.

* **cmp_func** `int function ($a, $b)`<br>
An optional callback that compares the array values or keys.

* **cmp_flag**<br>
A flag to determine, whether **cpm_func** should be applied to the values or the keys. Must be either `ArrayInterface::COMPARE_VALUE` or `ArrayInterface::COMPARE_KEY`.

* **value_cmp_func** `int function ($value1, $value2)`<br>
An optional callback that compares the array values. It may be set to `NULL` to use the internal comparison function.

* **key_cmp_func** `int function ($key1, $key2)`<br>
An optional callback that compares the array keys. It may be set to `NULL` to use the internal comparison function.

## Return value

Returns an array containing all the entries from the input that are present in the array object.

## Exceptions

Throws a `RuntimeException` if no value to compare from is found.

## Notes

This method is useful when you are processing data in a chain and need to diff a single input array against the (intermediary) processing result.

# Examples

…
