# Validation logics

In DDD, it is recommended to represent meaningful data (even if it is only one string) in class.
If so, the best place to implement validation logic is that class itself.
For example, in the Circle class mentioned above, only validation based on type was performed, but in actual applications it would be necessary to add additional validation logic as below.
```php
class Circle {
    public function __construct(Point $c, int $r) {...}
    public static function validateR(int $r) {
        if ($r < 0) {
            return Condition::poor('negative');
        } else {
            return Condition::fine($r);
        }
    }
}
```
Validation logic of `$r`, the second argument of the constructor, is defined with `validateR()`.
If the domain object implements the `validateXyz()` method for the parameter `$xyz` of the constructor, fadoc will automatically detect it and use it as validation logic.

You can define validation logic not only for constructor parameters, but also for other method parameters.
If you want to do so, define the `validateXyzForAbc()` method for the parameter `$xyz` of method `abc()`.