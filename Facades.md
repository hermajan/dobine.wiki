There are classes which can be used for manipulating data in database with your entities. They should represent [Facade pattern](https://en.wikipedia.org/wiki/Facade_pattern).

## [BaseFacade](https://github.com/hermajan/dobine/blob/master/src/Facades/BaseFacade.php)
Abstract class with some base methods for [CRUD](https://github.com/hermajan/dobine/wiki/Facades#crud) and getting entities.

## [CRUD](https://github.com/hermajan/dobine/blob/master/src/Facades/CRUD.php)
Trait with some [CRUD methods](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) for manipulating entities.

## [DobineFacade](https://github.com/hermajan/dobine/blob/master/src/Facades/DobineFacade.php)
Facade with some basic methods for manipulating entities which extends [BaseFacade](https://github.com/hermajan/dobine/wiki/Facades#basefacade).