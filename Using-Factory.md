# Using Factory

In the example given so far, we created objects with their constructors.  
However, in an actual program, it is often the case that we create objects by methods other than their constructors.  
By default fadoc uses the constructor to interpret the structure of the form array and create a domain object.  
However, you can overwrite that behavior by registering factory methods for classes.  
```php
$c->addConstructor('my\domain\Circle', ['my\domain\Factory', 'buildCircle']);
```
Here we are instructing fadoc to use `Factory::buildCircle()` to create `Circle` object.  
In this way, fadoc behaves like extracting the parameters of `buildCircle()` from the form array.

You can also pass an associative array of factory methods to the fadoc converter's constructor.