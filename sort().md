# Sorting functions

The `ArrayObject` extends the built-in sorting functions by returning the current object. The sorting itself is done by the parent methods.

## ArrayObject::asort()

Sorts the entries such that the keys maintain their correlation with the entries they are associated with.

### Function description

```php
public ArrayObject ArrayObject::asort ()
```

## ArrayObject::uasort()

This function sorts the entries such that keys maintain their correlation with the entry that they are associated with, using a user-defined comparison function.

### Function description

```php
public ArrayObject ArrayObject::uasort ( callable $cmp_function )
```

### Parameters

* **cmp_function** `function ( mixed $value1, mixed $value2 )`<br>
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second.

## ArrayObject::ksort()

Sorts the entries by key, maintaining key to entry correlations.

### Function description

```php
public ArrayObject ArrayObject::ksort ()
```

## ArrayObject::uksort()

This function sorts the keys of the entries using a user-supplied comparison function. The key to entry correlations will be maintained.

### Function description

```php
public ArrayObject ArrayObject::uksort ( callable $cmp_function )
```

### Parameters

* **cmp_function** `function ( mixed $key1, mixed $key2 )`<br>
The comparison function must return an integer less than, equal to, or greater than zero if the first argument is considered to be respectively less than, equal to, or greater than the second.


## ArrayObject::natsort()

This method implements a sort algorithm that orders alphanumeric strings in the way a human being would while maintaining key/value associations. String values are treated case-sensitive.

### Function description

```php
public ArrayObject ArrayObject::natsort ()
```

## ArrayObject::natcasesort()

This method implements a sort algorithm that orders alphanumeric strings in the way a human being would while maintaining key/value associations. String values are treated case-insensitive.

### Function description

```php
public ArrayObject ArrayObject::natcasesort ()
```

## Notes

If you want the array object sorted in reverse order, call `reverse()` on the sorted array object.