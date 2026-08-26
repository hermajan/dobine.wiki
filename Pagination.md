<i id="wiki-icon">📑</i>
<p id="wiki-perex">Classes which enhances <a href="https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/tutorials/pagination.html">Doctrine Pagination</a>.</p>

## [Paginator](https://github.com/hermajan/dobine/blob/master/src/Pagination/Paginator.php)
Class extends [Doctrine Paginator](https://github.com/doctrine/orm/blob/2.14.x/lib/Doctrine/ORM/Tools/Pagination/Paginator.php) with methods for applying pagination to queries and converting results to an array.

### applyPaging
Applies pagination to the underlying Doctrine query by setting `firstResult` (offset) and `maxResults` (limit). Returns the `Paginator` instance so calls can be chained.

### toArray
Converts the paginated results into a PHP array. Internally clones the iterator to avoid side effects. Returns an empty array if an exception occurs during iteration.

