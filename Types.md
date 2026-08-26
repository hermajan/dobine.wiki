<i id="wiki-icon">🔠</i>
<p id="wiki-perex">Custom mapping types for Doctrine entities.</p>

More information what the custom types are is in [Doctrine documentation](https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/cookbook/custom-mapping-types.html).

How to register them in:
* Doctrine - https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/cookbook/custom-mapping-types.html
* Nettrine - https://github.com/contributte/doctrine-dbal/blob/master/.docs/README.md#types
* [Symfony](#symfony) - https://symfony.com/doc/current/doctrine/dbal.html#custom-dbal-types

## [ArrayWithNullType](https://github.com/hermajan/dobine/blob/master/src/Types/ArrayWithNullType.php)
It is for saving empty arrays as null in Doctrine entities.

With [Nettrine](https://github.com/contributte/doctrine-dbal/blob/master/.docs/README.md#types) register this type like this:
```neon
nettrine.dbal:
	connection:
		types:
			array_with_null: Dobine\Types\ArrayWithNullType
```

To register this type in [Symfony](https://symfony.com/):
```yaml
doctrine:
    dbal:
        types:
            array_with_null: Dobine\Types\ArrayWithNullType
```

## [EnumType](https://github.com/hermajan/dobine/blob/master/src/Types/Enum/EnumType.php)
It is implementation of [Doctrine MySQL Enum type](https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/cookbook/mysql-enums.html#solution-2-defining-a-type).

You can define your enum like class which extends EnumType, for example like [ExampleEnum](https://github.com/hermajan/dobine/blob/master/src/Types/Enum/ExampleEnum.php). In your Doctrine entity register your custom enum like this:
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
			exampleEnum: Dobine\Types\Enum\ExampleEnum
		typesMapping:
			enum: string
```

To register your custom enum type in [Symfony](https://symfony.com/):
```yaml
doctrine:
    dbal:
        types:
            exampleEnum: Dobine\Types\Enum\ExampleEnum
        mapping_types:
            enum: string
```
