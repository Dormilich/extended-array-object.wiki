# ArrayObject::reverse()

Return an array object with elements in reverse order.

## Function description

```php
public ArrayObject ArrayObject::reverse ( [ bool $preserve_keys = false ] )
```

## Parameters

* **preserve_keys**<br>
If set to `TRUE` numeric keys are preserved. Non-numeric keys are not affected by this setting and will always be preserved. You can also use `ArrayInterface::PRESERVE_KEYS` and `ArrayInterface::IGNORE_KEYS` to make your code self-explaining.

## Return value

Returns the reversed array object.

## Exceptions

There are no exceptions to be thrown.

## Notes

Although **preserve_keys** should always be a boolean non-boolean values are cast to their boolean equivalent by PHP’s boolean filter.

## Examples

```php
use Dormilich\Core\ArrayObject;

$xarray = new ArrayObject(["php", 4.0, ["green", "red"]]);

print_r((array) $xarray->reverse());
print_r((array) $xarray->reverse(true));
``` 
```
Array
(
    [0] => Array
        (
            [0] => green
            [1] => red
        )

    [1] => 4
    [2] => php
)
Array
(
    [2] => Array
        (
            [0] => green
            [1] => red
        )

    [1] => 4
    [0] => php
)
``` 