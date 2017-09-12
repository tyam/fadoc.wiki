# String representation

The string representation of scalar values that fadoc regards as "correct" is as follows.


## bool values

Accepts the next character string with ignore-case.
```php
't', 'true', 'y', 'yes', '1', 'f', 'false', 'n', 'no', '0'
```

## int values

Follows `intval()`, only decimal numbers.


## float values

Follows `floatval()`.


## string values

Accepts an arbitrary string, includes an empty string.
