Here are custom mapping types for Doctrine entities. More information what the custom types are is in [Doctrine documentation](https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/cookbook/custom-mapping-types.html).

How to register them in:
* Doctrine - https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/cookbook/custom-mapping-types.html
* Nettrine - https://github.com/contributte/doctrine-dbal/blob/master/.docs/README.md#types

## [ArrayWithNullType](https://github.com/hermajan/dobine/blob/master/src/Types/ArrayWithNullType.php)
It is for saving empty arrays as null in Doctrine entities.

## [EnumType](https://github.com/hermajan/dobine/blob/master/src/Types/EnumType.php)
It is implementation of [Doctrine MySQL Enum type](https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/cookbook/mysql-enums.html#solution-2-defining-a-type).

You can define your enum like class which extends EnumType, for example like [ExampleEnum](https://github.com/hermajan/dobine/blob/master/src/Types/ExampleEnum.php). In your Doctrine entity register your custom enum like this:
```php
/**
 * @var string
 * @Doctrine\ORM\Mapping\Column(name="example", type="exampleEnum", nullable=false)
 */
private $example;
```

With [Nettrine](https://github.com/contributte/doctrine-dbal/blob/master/.docs/README.md#types) register enums like this:
```neon
nettrine.dbal:
	connection:
		charset: utf8mb4
		driver: pdo_mysql
		types:
			exampleEnum: Dobine\Types\ExampleEnum
		typesMapping:
			enum: string
```
Where `exampleEnum` is the custom type name which you use in entity and `Dobine\Types\ExampleEnum` is full class name of your enum class.