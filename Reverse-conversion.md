# Reverse conversion

You can also use fadoc to convert a domain object to a form array.  

```php
class Point {
    private $x, y;
    public function __construct(int $x, int $y) {...}
    public getX() { return $this->x; }
    public getY() { return $this->y; }
}
class Circle {
    private $c, $r;
    public function __construct(Point $c, int $r) {...}
    public function getC() { return $this->c; }
    public function getR() { return $this->r; }
    public function intersects(Circle $another): bool {...}
}

$c = new tyam\fadoc\Converter();
$args = ['another' => new Circle(new Point(3, 5), 10)];
$form = $c->formulize(['my\domain\Circle', 'intersects'], $args);
```

Since `formulize()` does not fail, the resulting value of this method is exact a form array.

fadoc looks for the getter method `getFoo()` if it requires the value of the constructor parameter `$foo`.  
For example, since the name of the first argument of the `Circle` constructor is `$c`, `getC()` is used to get the value of the property `c`.

## When using a factory

If you use a factory method to instantiate a domain object, it is inappropriate for the domain object itself to provide arguments to it.  
This is because the parameters of the constructor may be completely different from those of the factory method.

If a factory is registered, fadoc uses the _extractor method_ which has the reverse role of the factory method.
```php
public function extractForBuildCircle(Circle $x) {...}
```
The extractor receives a domain object and returns values that will be all arguments of the factory method.  
You do not need to convert the value to be returned to a string, leave it as an object.  
fadoc looks for the extractor with the following name.
- If the name of the factory method is '__invoke', it becomes 'extract'
- If the name of the factory method is 'xyz', it becomes 'extractForXyz'

