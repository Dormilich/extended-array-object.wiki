# ArrayObject::back()

Returns the ArrayObject that created this ArrayObject through one of its methods. This is particularly helpful in a chained flow, where normally there is no way of accessing an ArrayObject that is not returned by a method. This can happen if you modify the ArrayObject (e.g. using `splice()`) but want to use the modified original ArrayObject.

## Function description

```php
public ArrayObject ArrayObject::back ()
```

## Parameters

This method does not accept parameters.

## Return value

Returns the previous ArrayObject.

## Notes

Methods that update the current instance (currently) do not create a history entry for that change. 

- `pop()`
- `push()`
- `shift()`
- `unshift()`
- `shuffle()`
- `splice()` puts the modified object into the history but not the one before the modification
- `*sort()`
- `walk()`

The originating ArrayObject should not be set manually.

## Exceptions

Throws an `UnderflowException` if there is no previous ArrayObject available. 

## Examples
```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject([1,2,3,4,5]);
$result = $xarray
    ->splice(1, 2)
    ->back()
    ->map(function($num) {
        return 2 * $num;
    })
;

print_r((array) $result);
```
```
Array
(
    [0] => 2
    [1] => 8
    [2] => 10
)
```