<i id="wiki-icon">🔔</i>
<p id="wiki-perex">Classes which enhances <a href="https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/reference/events.html">Doctrine event subscribers</a>.</p>

## [TablePrefixSubscriber](https://github.com/hermajan/dobine/blob/master/src/Subscribers/TablePrefixSubscriber.php)
Subscriber can setup database table prefixes for you Doctrine entities. It is inspired by [Doctrine TablePrefix listener](https://www.doctrine-project.org/projects/doctrine-orm/en/2.14/cookbook/sql-table-prefixes.html).

### Nette configuration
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

### Symfony configuration

In a [Symfony](https://symfony.com/) project, register the subscriber as a service in your `config/services.yaml`. The subscriber needs `namespace` and `prefix` parameters passed as an array:

```yaml
parameters:
    database.namespace: 'App'
    database.prefix: 'prefix_'

services:
    Dobine\Subscribers\TablePrefixSubscriber:
        arguments:
            - namespace: '%database.namespace%'
              prefix: '%database.prefix%'
        tags:
            - { name: doctrine.event_subscriber }
```

The `doctrine.event_subscriber` tag ensures Symfony's [DoctrineBundle](https://symfony.com/doc/current/doctrine/events.html) automatically registers it with the Doctrine event system.

Alternatively, if you prefer to keep the parameters together, you can define them as a single parameter:

```yaml
parameters:
    database:
        namespace: 'App'
        prefix: 'prefix_'

services:
    Dobine\Subscribers\TablePrefixSubscriber:
        arguments:
            - '%database%'
        tags:
            - { name: doctrine.event_subscriber }
```
