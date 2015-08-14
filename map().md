# ArrayObject::map()

Returns an array containing all the elements of the array after applying the callback function to each one.

## Function description

```php
public ArrayObject ArrayObject::map ( callable $callback [ , bool $preserve_keys = false ] )
```

## Parameters

* **callback** `mixed function ( mixed $value, mixed $key )`<br>
Callback function to run for each element in the array object.

* **preserve_keys**<br>
When set to `TRUE` keys will be preserved. Default is `FALSE` which will reindex the array numerically. You can also use `ArrayInterface::PRESERVE_KEYS` and `ArrayInterface::IGNORE_KEYS` to make your code self-explaining.

## Return value

Returns the array object of the altered elements.

## Exceptions

Throws a `LogicException` if **callback** is not a valid callback in the calling context.

## Notes

The behaviour of `map()` differs from `array_map()` as the latter does not preserve keys. The downside of not having a variable number of parameters in **callback** is (IMO) outweighted by having access to the array object’s keys and values simultaneously and not losing the key-value association within the array.

## Examples

```php
use Dormilich\Core\ArrayObject;

function show_Spanish($name, $number)
{
    return "The number $number is called $name in Spanish";
}

$xarray = new ArrayObject([1 => "uno", 2 => "dos", 3 => "tres", 4 => "cuatro", 5 => "cinco"]);
print_r((array) $xarray->map("show_Spanish"));
```
```
Array
(
    [0] => The number 1 is called uno in Spanish
    [1] => The number 2 is called dos in Spanish
    [2] => The number 3 is called tres in Spanish
    [3] => The number 4 is called cuatro in Spanish
    [4] => The number 5 is called cinco in Spanish
)
```
* example preserving keys
```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["John" => 50, "Allan" => 65, "Jane" => 75, "Marc" => 37]);
$grades = ['F', 'D', 'C', 'B', 'A'];
$result = $xarray->map(function ($points) use ($grades) {
    return $grades[floor($points / 20)];
}, true);

print_r((array) $result);
```
```
Array
(
    [John] => C
    [Allan] => B
    [Jane] => B
    [Marc] => D
)
```