# ArrayObject::json()

Returns the JSON representation of the ArrayObject’s array data.

## Function description

```php
public string ArrayObject::json ( [ $options = 0 [ , $depth = 512 ] ] )
```

## Parameters

* **options**<br>
Bitmask consisting of `JSON_HEX_QUOT`, `JSON_HEX_TAG`, `JSON_HEX_AMP`, `JSON_HEX_APOS`, `JSON_NUMERIC_CHECK`, `JSON_PRETTY_PRINT`, `JSON_UNESCAPED_SLASHES`, `JSON_FORCE_OBJECT`, `JSON_PRESERVE_ZERO_FRACTION`, `JSON_UNESCAPED_UNICODE`.

* **depth**<br>
The maximum depth of recursion into the structure to serialize.

## Return value

Returns a JSON encoded string.

## Exceptions

Throws a `RuntimeException` on error. This exception contains the error code from `json_last_error()` in its `code` property.