Classes which enhances [Doctrine event subscribers](https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/reference/events.html).

## [TablePrefixSubscriber](https://github.com/hermajan/dobine/blob/master/src/Subscribers/TablePrefixSubscriber.php)
Subscriber can setup database table prefixes for you Doctrine entities. It is inspired by [Doctrine TablePrefix listener](https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/cookbook/sql-table-prefixes.html).

In [Nette configuration](https://doc.nette.org/en/configuring) and with [Nettrine DBAL](https://github.com/contributte/doctrine-dbal) installed you can register it like this:
```neon
parameters:
	database:
		namespace: App
		prefix: "prefix_"

services:
	tablePrefix:
		factory: Dobine\Subscribers\TablePrefixSubscriber(%database%)
		tags: [nettrine.subscriber]
```