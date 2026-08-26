<i id="wiki-icon">🪶</i>
<p id="wiki-perex"><a href="https://www.php.net/manual/en/language.oop5.traits.php">PHP traits</a> which can be used in your <a href="https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/reference/basic-mapping.html#basic-mapping">Doctrine entities</a> to add common properties and behavior.</p>

## [Arrayable](https://github.com/hermajan/dobine/blob/master/src/Properties/Arrayable.php)
Trait for converting an entity from and to an array. Method `fromArray` sets entity properties from an associative array and `toArray` returns entity properties as an array.

## [Iconable](https://github.com/hermajan/dobine/blob/master/src/Properties/Iconable.php)
Trait that adds an `icon` column to the entity with getter and setter.

## [Localable](https://github.com/hermajan/dobine/blob/master/src/Properties/Localable.php)
Trait that adds a `locale` column to the entity with getter and setter for storing locale information.

## [Sluggable](https://github.com/hermajan/dobine/blob/master/src/Properties/Sluggable.php)
Trait that adds a `slug` column to the entity with getter and setter for URL-friendly identifiers.

## [Sortable](https://github.com/hermajan/dobine/blob/master/src/Properties/Sortable.php)
Trait that adds `order` and `visible` columns to the entity. Can be used for ordering records and hiding them by the boolean value of `visible`.

## [Textable](https://github.com/hermajan/dobine/blob/master/src/Properties/Textable.php)
Trait that adds `name` and `description` text columns to the entity with getters and setters.

## [Treeable](https://github.com/hermajan/dobine/blob/master/src/Properties/Treeable.php)
Trait that adds `parent` and `children` properties for building tree structures with Doctrine. Includes a `buildTree` method for generating a nested array representation.

## Dates

### [Creatable](https://github.com/hermajan/dobine/blob/master/src/Properties/Dates/Creatable.php)
Trait that adds a `created` datetime column which is automatically set on persist via `@PrePersist`.

### [Dateable](https://github.com/hermajan/dobine/blob/master/src/Properties/Dates/Dateable.php)
Trait that uses [Creatable](#creatable) and adds an `updated` datetime column which is automatically set on update via `@PreUpdate`.

## Ids

### [Id](https://github.com/hermajan/dobine/blob/master/src/Properties/Ids/Id.php)
Trait that adds an auto-incremented integer `id` column as the primary key with getter and setter.

### [IdBig](https://github.com/hermajan/dobine/blob/master/src/Properties/Ids/IdBig.php)
Trait that adds a `bigint` `id` column as the primary key. The setter throws `NotSupported` because the ID is set by the database.

### [Identable](https://github.com/hermajan/dobine/blob/master/src/Properties/Ids/Identable.php)
Trait that adds a unique `ident` string column. The setter uses `Strings::identify` to convert the value to camelCase.

## Knp

### [Translatable](https://github.com/hermajan/dobine/blob/master/src/Properties/Knp/Translatable.php)
Trait that integrates [KnpDoctrineBehaviors](https://github.com/KnpLabs/DoctrineBehaviors) translatable functionality with a helper `getTranslation` method.

### [Translation](https://github.com/hermajan/dobine/blob/master/src/Properties/Knp/Translation.php)
Trait that integrates [KnpDoctrineBehaviors](https://github.com/KnpLabs/DoctrineBehaviors) translation functionality and adds a fixed-length `locale` column.
