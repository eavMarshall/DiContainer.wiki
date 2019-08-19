A few [Gotcha](https://en.wikipedia.org/wiki/Gotcha_%28programming%29) moments to look out for

### Containers keep their own state
Classes that implement the interface SingleInstance return the same instance. But only for instances created by that container.

```php
class MyClass implements SingleInstance {}

// get MyClass twice
$firstContainer= new DIContainer();
$myClass1 = $firstContainer->getInstanceOf(MyClass::class);
$myClass2 = $firstContainer->getInstanceOf(MyClass::class);
$this->assertSame($myClass1, $myClass2); //pass $myClass1 and $myClass2 are the same instance

//create a second container and get MyClass again
$secondContainer= new DIContainer();
$myClass3 = $secondContainer->getInstanceOf(MyClass::class);

$this->assertSame($myClass1, $myClass3); //fail, not the same instance
```

### Constructor parameters without type hinting
The default behavior is to pass a null for parameters without type hinting

```php
class MyClass {
  private $name;
  public function __construct($name) {
    $this->name = $name;
  }

  public function getName()
  {
    return $this->name;
  }
}

$diContainer= new DIContainer();
$myClass1 = $diContainer->getInstanceOf(MyClass::class);
$this->assertNull($myClass1->getName()); //passes name is null
```

### Circular dependency
This can can happen on objects that are not of SingleInstance.