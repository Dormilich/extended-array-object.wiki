# ArrayObject::reduce()

Applies iteratively the callback function to the elements of the array, so as to reduce the array to a single value. 

## Function description

    public ArrayObject ArrayObject::reduce( callable $callback [ , mixed $initial ] )

## Parameters

* **callback** `mixed callback ( mixed $carry , $mixed $item )`
    - **carry**<br> Holds the return value of the previous iteration; in the case of the first iteration it instead holds the value of the first element.

    - **item**<br> Holds the value of the current iteration.

* **initial**<br>
If supplied it will be used at the beginning of the process, or as a final result in case the array is empty.

## Return values

Returns the resulting value.

If the array object is empty and **initial** is not passed `NULL` is returned. 

## Exceptions

Throws a `LogicException` if **callback** is not a valid callback in the calling context.

## Notes

`reduce()` and `array_reduce()` differ in their treatment of the initial value. The array function will use `NULL` if the initial value is not passed, while the array object will use its first value.

## Examples

```
use Dormilich\Core\ArrayObject;

function multiplication($carry, $item)
{
    $carry *= $item;
    return $carry;
}

$xarray = new ArrayObject([1, 2, 3, 4, 5]);
echo $xarray->reduce('multiplication');
```
```
120
```

## ToDo

- add error catch for callable’s validity
- change the interface so that I can get the number of passed parameters