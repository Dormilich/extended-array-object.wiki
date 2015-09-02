# ArrayObject::filter()

Iterates over each value in the array passing them to the callback function. If the callback function returns true, the current value from the array is returned into the result array. Array keys are preserved.

## Function description

```php
public ArrayObject ArrayObject::filter ( callable $callback )
```

## Parameters

* **callback** `bool function ( mixed $value [ , mixed $key ] )`<br>
The callback function to use.


## Return value

Returns an array object with the filtered results.

## Exceptions

Throws a `LogicException` if **callback** is not a valid callback in the calling context.

## Notes

When available (PHP 5.6+), `filter()` uses the native implementation with the `ARRAY_FILTER_USE_BOTH` flag.

## Examples

```php
use Dormilich\Core\ArrayObject;

function odd($var)
{
    // returns whether the input integer is odd
    return ($var & 1);
}

$xarray = new ArrayObject(["a"=>1, "b"=>2, "c"=>3, "d"=>4, "e"=>5]);
print_r((array) $xarray->filter("odd"));
```
```
Array
(
    [a] => 1
    [c] => 3
    [e] => 5
)
```