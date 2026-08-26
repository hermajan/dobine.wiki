<i id="wiki-icon">🧱</i>
<p id="wiki-perex">Classes which can be used for manipulating data in database with your entities.</p>

They should represent [Facade pattern](https://en.wikipedia.org/wiki/Facade_pattern).

## [BaseFacade](https://github.com/hermajan/dobine/blob/master/src/Facades/BaseFacade.php)
Abstract class with base [CRUD methods](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) for getting, saving, reloading and deleting entities.

## [DobineFacade](https://github.com/hermajan/dobine/blob/master/src/Facades/DobineFacade.php)
Facade which extends [BaseFacade](https://github.com/hermajan/dobine/wiki/Facades#basefacade) with methods for grabbing entities by ID (`grabById`), getting data for `<select>` tags (`gatherForSelect`) and searching entities (`search`).