# Errors

If the conversion is not successful, the fadoc converter will return errors as an array.  
```php
$form = ['another' => [
  'c' => ['x' => '0', 'y' => 'abc'],  // y is not int!
  // r is missing!
]];
$condition = $c->objectize(['my\domain\Circle', 'intersects'], $form);
if ($condition->isPoor()) {
　$error = $condition->describe();
　echo $error['another']['c']['y'];  // prints 'invalid'
　echo $error['another']['r'];  // prints 'required'
}
```

The error array has a similar shape of the form array, but it contains only the item related to errors.  
The error is represented by a simple character string like 'invalid' or 'required'.  
All errors reported by fadoc are as follows.

_arrayRequired_

- type declared as a class. But the corresponding value in form array is not an array, that is, string or null.
- type declared as an array. But the corresponding value in form array is not an array, that is, string or null.

_required_

- type is declared. But the corresponding value in form array is null.
- type declared as a scalar except for string, that is, int, bool or float. But the corresponding value in form array is the empty string.  NOTE: If type is declared as string, the empty string will not cause error.
- type declared as polymorphic. But `__selection` does not exist (See other page for detail).

_scalarRequired_

- type declared as a scalar. But the corresponding value in form array is an array.

_invalid_

- type declared as a scalar. But the corresponding value cannot be read as string representation of that type.
- type declared as polymorphic. But the class specified by `__selection` cannot be found.

If the domain object provides validation logic, errors occurred in that is reported as it is from the fadoc converter.  
To change the error value from a simple string, override `mapError()` method by inheritance.

