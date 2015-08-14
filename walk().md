# ArrayObject::walk()

Apply a user-defined callback function to each element of the array.

## Function description

```php
public ArrayObject ArrayObject::walk ( callable $callback [ , mixed $userdata ] )
```

## Parameters

* **callback** `function ( mixed $value, $mixed $key [ , mixed $userdata ] )`<br>
The function applied to all elements.

* **userdata**<br>
If the optional **userdata** parameter is supplied, it will be passed as the third parameter to the callback.

## Return value

Returns the array object.

## Exceptions

Throws a `RuntimeException` if `walk()` does not succeed.

Throws a `LogicException` if **callback** is not a valid callback in the calling context.

## Notes

If **callback** needs to be working with the actual values of the array, specify the first parameter of callback as a reference. Then, any changes made to those elements will be made in the original array itself. 

Only the values of the array may potentially be changed; its structure cannot be altered, i.e., the programmer cannot add, unset or reorder elements. If the callback does not respect this requirement, the behavior of this function is undefined, and unpredictable. 

## Examples

```php
use Dormilich\Core\ArrayObject;

function test_alter(&$item1, $key, $prefix)
{
    $item1 = "$prefix: $item1";
}

function test_print($item2, $key)
{
    echo "$key. $item2\n";
}

$xarray = new ArrayObject(["d" => "lemon", "a" => "orange", "b" => "banana", "c" => "apple"]);

echo "Before ...:\n";
$xarray->walk('test_print');

$xarray->walk('test_alter', 'fruit');
echo "... and after:\n";

$xarray->walk('test_print');
```
```
Before ...:
d. lemon
a. orange
b. banana
c. apple
... and after:
d. fruit: lemon
a. fruit: orange
b. fruit: banana
c. fruit: apple
```