# fadoc wiki

In DDD (Domain Driven Design), "expressive domain objects" carry domain logic.
Domain logic is represented by methods of domain objects, and their parameters are also domain objects.
fadoc automatically converts a form array sent from the browser into the parameters of the domain logic.

For example, if you have the following method
```php
public function someMethod($arg0, $arg1) {...}
```
There is no objection that the shape of the corresponding form array will be as follows.
```php
['arg0' => ..., 'arg1' => ...]
```
However, since it does not show WHAT each argument should be, it is impossible to judge how to convert and whether the shape of the form array is appropriate or not.

As of PHP version 7, it is now possible to include type declarations in methods.
```php
public function someMethod(string $arg0, int $arg1 = 0) {...}
```
This makes it possible to distinguish between "correct" one and "incorrect" one.
The next one is correct: 
```php
['arg0' => 'abc', 'arg1' => '3']
```
and the next one is incorrect:
```php
['arg0' => ['foo' => '10', 'bar' => '20'], 'arg1' => 'abc']
```

To illustrate the usefulness of automatic conversion of fadoc, let's give a more practical example.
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
```
When calling `Circle::intersects()` as domain logic, the shape of the form array representing that parameters becomes
```php
['another' => [
  'c' => ['x' => '0', 'y' => '20'],
  'r' => '10'
]]
```
fadoc can validate the shape of the form array and convert it to a domain object, according to the type declarations of the method.

In the above case, the HTML looks as follows.
```html
<input type="text" name="form[another][c][x]" value="0">
<input type="text" name="form[another][c][y]" value="20">
<input type="text" name="form[another][r]" value="10">
```

To actually convert, use fadoc as follows.
```php
$c = new tyam\fadoc\Converter();
$condition = $c->objectize(['my\domain\Circle', 'intersects'], $input['form']);
if ($condition->isFine()) {
  list($another) = $condition->get();
  $result = $myCircle->intersects($another);
} else {
  // validation error...
}
```

In Line 2, `objectize()` converts the form array to the domain object.
For the first argument, specify the method you want to call as an action and pass the form array as the second argument.
`objectize()` returns a list of domain objects that become arguments of the method if the conversion succeeds, and returns an error if the conversion fails (it is a validation error).
Now, `$another` is an instance of Circle.

Determining the shape of the form array in this way is only possible with type information introduced in PHP7 and expressive domain objects derived from DDD.
It can not be done in traditional way like expressing all data structures in an associative array.

Describing the domain object expressively and declaring its type makes it possible to write a more concise and more understandable program by eliminating peripheral glue code like the Form class.