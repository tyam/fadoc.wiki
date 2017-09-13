# Validating a single value

In the process of converting a form array to a domain object, fadoc can validate the form array.  
By extracting the validation from this conversion, It is also possible to validate a single value of a form array.

```php
class Point {
    private $x, y;
    public function __construct(int $x, int $y) {...}
}
class Circle {
    private $c, $r;
    public function __construct(Point $c, int $r) {...}
    public function intersects(Circle $another): bool {...}
}

$form = ['another' => ['r' => 'abc']];
$c = new tyam\fadoc\Converter();
$condition = $c->validate(['my\domain\Circle', 'intersects'], $form);
if ($condition->isFine()) {
  // validation succeeded.
  $undefined = $condition->get();  // the result value on success is undefined.
} else {
  // validation failed.
  $error = $condition->describe();
  echo $error['another']['r'];  // prints 'invalid'
}
```

You may think that you do not want to validate only one value of the form array elements.  
However, this function is useful when you want to equip a real-time validation to the form.  
In general, a real-time validation is often written in javascript, but if you use this function you can omit describing validation logics in javascript.
