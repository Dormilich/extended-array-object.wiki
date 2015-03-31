# Inherited functionality

Since the extended array object inherits form the native `ArrayObject` a couple of useful functionality is built-in.

## Array-like access

Array elements can be read and written like with a regular array:

```
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject([1, 2, 3, 4]);
// read
$one = $xarray[0];
// write
$xarray[1] = 'foo';
// isset
$is_set = isset($xarray['foo']);
// unset
unset($xarray[3]);
```
## Type casting

The array object can be converted to an array.
```
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject([1, 2, 3, 4]);

$array = (array) $xarray;
```
## Using array functions

The array object can be used directly in the following array functions:

* `count()`

* `json_encode()`

## Using `foreach`

The array object can be directly looped over in a `foreach` loop. Be aware however that changing an array value via reference does not work.

## Constructor

You can pass in any constructor option you are allowed by `\ArrayObject::__construct()`

## Chaining

All methods that would return an array will return an instance of `ArrayObject` to allow further processing of the results. Note that `push()`, `shuffle()`, `unshift()`, and `walk()` return the current object while the other methods will return a new object.

If an error is encountered an exception will be thrown to prevent the chain processing unintended or invalid array data.