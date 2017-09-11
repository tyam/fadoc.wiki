# Polymorphism

Sometimes we want to accept different types as parameters of a method.  
In object-oriented programming, in that case we declare the type of that parameter as an abstract class or interface.  

On the other hand, the form array contains arguments that can instantiate an instance of a concrete class, but fadoc cannot tel which class the value of the form represents.  
For that reason, in such a case, we will provide one array to indicate the class information.

```php
interface Shape {
  public function draw(Graphics $g);
}
class Point implements Shape {
  private $x, $y;
  public function __construct(int $x, int $y) {...}
  public function draw(Graphics $g) {...}
}
class Circle implements Shape {
  private $c, $r;
  public function __construct(Point $c, int $r) {...}
  public function draw(Graphics $g) {...}
}
class Canvas {
  public function draw(Shape $shape) {...}
}
```

We represent the argument of `Canvas::draw()` as a form array, but we can pass both Point and Circle to `$shape`.  
The form array should be as follows.  

```php
['shape' => [
  '__selection' => 'Point', 
  'Point' => ['x' => '10', 'y' => '-5']
]];
```

fadoc regards an argument named '__selection' as class to instantiate and reads the element of that class name as arguments to the constructor.  
Since the class name is explicitly specified, the form array can contain unnecessary data as follows.

```php
['shape' => [
  '__selection' => 'Point', 
  'Point' => ['x' => '10', 'y' => '-5'], 
  'Circle' => ['c' => ['x' => '0', 'y' => '20'], 'r' => '5']
]
```

The target class is searched in the same namespace as the action method.  
In the above example, if `Canvas` belongs to the `my\domain` namespace, `Point` and `Circle` are searched here.


