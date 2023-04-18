There are few [PHP traits](https://www.php.net/manual/en/language.oop5.traits.php) which you can use in your Doctrine entities.

## [Created](https://github.com/hermajan/dobine/blob/master/src/Attributes/Created.php)
This is for saving `created` column in database which saves current datetime.

## [Id](https://github.com/hermajan/dobine/blob/master/src/Attributes/Id.php)
It is for creating auto incremented `id` column which can be read from database but not set (database sets it alone).

## [Sortable](https://github.com/hermajan/dobine/blob/master/src/Attributes/Sortable.php)
Trait creates `order` and `visible` columns which can be used for ordering your records and hiding them somewhere in your code by the boolean value of `visible` column.