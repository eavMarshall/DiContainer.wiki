```php
$diContainer = new DIContainer();
$myClass = $diContainer->getInstanceOf(MyClass::class);
```

The function getInstanceOf will return a instance of MyClass with all it's dependencies and their dependencies injected into the constructor.