<i id="wiki-icon">👾</i>
<p id="wiki-perex">Custom <a href="https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/reference/basic-mapping.html#basic-mapping">Doctrine entities</a>.</a>

## [BaseEntity](https://github.com/hermajan/dobine/blob/master/src/Entities/BaseEntity.php)
Abstract entity class which can be extended. Uses [Arrayable](https://github.com/hermajan/dobine/wiki/Properties#arrayable) trait and Nette `SmartObject`.

## [DobineEntity](https://github.com/hermajan/dobine/blob/master/src/Entities/DobineEntity.php)
Entity with [Id](https://github.com/hermajan/dobine/wiki/Properties#id) which extends [BaseEntity](https://github.com/hermajan/dobine/wiki/Entities#baseentity).

## Accessors

### [Accessors](https://github.com/hermajan/dobine/blob/master/src/Entities/Accessors/Accessors.php)
Trait that provides magic `__get` and `__set` methods for accessing entity properties dynamically.

### [NetteAccessors](https://github.com/hermajan/dobine/blob/master/src/Entities/Accessors/NetteAccessors.php)
Trait that provides a `getFromValues` method for setting entity properties from a Nette `ArrayHash`.

