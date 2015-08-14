# Welcome to the extended-array-object wiki!

This project intends to bring the native PHP array functions into object oriented programming. While the native `ArrayObject` is a good start it supports only little more than sorting. 

Therefore—and to unify the sometimes inconsequent argument list—I strive to add the missing functions as extension to the `ArrayObject`. For the most part I have tried to keep as close to the original function as possible, but some functions had to be modified to make sense in an object oriented environment (e.g. the `map()` method) and others had to be renamed (e.g. `array_merge()`). I took some inspiration from JavaScript’s _Array_ implementation, although it doesn’t deal with associative arrays.

## Function list

- [back](https://github.com/Dormilich/extended-array-object/wiki/back())
- [changeKeyCase](https://github.com/Dormilich/extended-array-object/wiki/changeKeyCase())
- [concat](https://github.com/Dormilich/extended-array-object/wiki/concat())
- [contains](https://github.com/Dormilich/extended-array-object/wiki/contains())
- [countValues](https://github.com/Dormilich/extended-array-object/wiki/countValues())
- diff:
    + [diff](https://github.com/Dormilich/extended-array-object/wiki/diff())
    + [xdiff](https://github.com/Dormilich/extended-array-object/wiki/xdiff())
    + [kdiff](https://github.com/Dormilich/extended-array-object/wiki/kdiff())
    + [xkdiff](https://github.com/Dormilich/extended-array-object/wiki/xkdiff())
    + [adiff](https://github.com/Dormilich/extended-array-object/wiki/adiff())
    + [xadiff](https://github.com/Dormilich/extended-array-object/wiki/xadiff())
- [filter](https://github.com/Dormilich/extended-array-object/wiki/filter())
- [flip](https://github.com/Dormilich/extended-array-object/wiki/flip())
- [from](https://github.com/Dormilich/extended-array-object/wiki/from())
- intersect:
    + [intersect](https://github.com/Dormilich/extended-array-object/wiki/intersect())
    + [xintersect](https://github.com/Dormilich/extended-array-object/wiki/xintersect())
    + [kintersect](https://github.com/Dormilich/extended-array-object/wiki/kintersect())
    + [xkintersect](https://github.com/Dormilich/extended-array-object/wiki/xkintersect())
    + [aintersect](https://github.com/Dormilich/extended-array-object/wiki/aintersect())
    + [xaintersect](https://github.com/Dormilich/extended-array-object/wiki/xaintersect())
- [join](https://github.com/Dormilich/extended-array-object/wiki/join())
- [keys](https://github.com/Dormilich/extended-array-object/wiki/keys())
- [map](https://github.com/Dormilich/extended-array-object/wiki/map())
- [merge](https://github.com/Dormilich/extended-array-object/wiki/merge())
- [pop](https://github.com/Dormilich/extended-array-object/wiki/pop())
- [push](https://github.com/Dormilich/extended-array-object/wiki/push())
- [rand](https://github.com/Dormilich/extended-array-object/wiki/rand())
- [reduce](https://github.com/Dormilich/extended-array-object/wiki/reduce())
- [replace](https://github.com/Dormilich/extended-array-object/wiki/replace())
- [reverse](https://github.com/Dormilich/extended-array-object/wiki/reverse())
- [search](https://github.com/Dormilich/extended-array-object/wiki/search())
- [shift](https://github.com/Dormilich/extended-array-object/wiki/shift())
- [shuffle](https://github.com/Dormilich/extended-array-object/wiki/shuffle())
- [slice](https://github.com/Dormilich/extended-array-object/wiki/slice())
- sort:
    + asort [&#8627;](http://php.net/manual/en/arrayobject.asort.php)
    + uasort [&#8627;](http://php.net/manual/en/arrayobject.uasort.php)
    + ksort [&#8627;](http://php.net/manual/en/arrayobject.ksort.php)
    + uksort [&#8627;](http://php.net/manual/en/arrayobject.uksort.php)
    + natsort [&#8627;](http://php.net/manual/en/arrayobject.natsort.php)
    + natcasesort [&#8627;](http://php.net/manual/en/arrayobject.natcasesort.php)
- [splice](https://github.com/Dormilich/extended-array-object/wiki/splice())
- [unique](https://github.com/Dormilich/extended-array-object/wiki/unique())
- [unshift](https://github.com/Dormilich/extended-array-object/wiki/unshift())
- [values](https://github.com/Dormilich/extended-array-object/wiki/values())
- [walk](https://github.com/Dormilich/extended-array-object/wiki/walk())

## Renamed array functions

Some methods have been renamed to better describe their functionality:

- `array_merge()` as `concat()` (it does not merge numeric keys)
- `array_replace()` as `merge()` (additionally to replacing existing keys it also appends excess data)
- `implode()` as `join()`
- `in_array()` as `contains()`

## Functions with slightly modified behaviour or syntax

- `map()` does not accept multiple arrays. Instead it will always pass the keys and values of the array object to the callback.
- `rand()` returns the array elements instead of only the keys.
- `reduce()`, if no initial value is given, the first array element is used as initial value.
- `*sort()`, the native sort methods (ksort/asort) are extended to return the object instance.

## Functions with drastically changed behaviour or syntax

A detailed description of the behaviour and how to call them is described at the appropriate wiki pages.

- `array_diff_*()` as `diff()`, `kdiff()`, and `adiff()`. These methods optionally accept callback functions for comparing entries.
- `array_intersect_*()` as `intersect()`, `kintersect()`, and `aintersect()`. These methods optionally accept callback functions for comparing entries.
- `replace()` is a method that works like `array_replace()` only without appending excess data.

## ToDo
- check again which methods might need an error catcher
- adding tests to diff/intersect checking argument variations 