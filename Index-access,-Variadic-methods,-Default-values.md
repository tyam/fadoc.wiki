# Index access, Variadic methods, Default values

## Index access

So far, we have introduced a form array as an associative array from parameter name to value.  
However, you can also build a form array as an indexed array.  
Taking `Circle` constructor above as an example: 

```php
public function __construct(Point $c, int $r) {...}
```
Forms bellow are interpreted in the same way.

```php
['c' => ['x' => '10', 'y' => '-5'], 'r' => '3'];
[ 0  => [ 0  => '10',  1  => '-5'],  1  => '3'];
```

Subscripts are not generally easy to understand, but subscripts are the only way to specify if the method is variadic, as described below.


## Variadic methods

Even if the method accepts variable length arguments, the form array does not change its shape.  
```php
public function sprintf(string $format, ...$values) {...}
```
If the specification of the method is above, the shape of the form array is as follows.
```php
[0 => '*ERROR: %s L%d: %s', 1 => 'script.php', 2 => '48', 3 => 'unexpected end of file'];
```
Note that variable `$values` ​​is an array in the running method, but not in the form array.  
Also note that it is necessary to use index access instead of name access to represent variable length arguments in a form array.
  
fadoc does not consider the following form arrays as appropriate.
```php
['format' => '...', 'values' => 'script.php', 'values' => '48', 'values' => 'unexpected end of file'];
['format' => '...', 'values' => [0 => 'script.php', 1 => '48', 2 => 'unexpected end of file'];
```


## Default values

If a parameter has a default value, the corresponding array element may be omitted.  
"Omitting" means that its value is empty. For empty strings and arrays without elements, fadoc does not consider them as empty.

If the default value is adopted, the validation logic defined for the domain object will not be called.  
Because the default value is not data coming from "external".