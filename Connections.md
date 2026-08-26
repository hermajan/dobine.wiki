<i id="wiki-icon">🖇️</i>
<p id="wiki-perex">Classes for connecting to a database via <a href="https://www.doctrine-project.org/projects/doctrine-dbal/en/current/index.html">Doctrine DBAL</a>.

There is support for loading parameters from configuration files and managing environments.

## [DBAL](https://github.com/hermajan/dobine/blob/master/src/Connections/DBAL.php)
Class for getting a connection to a MySQL database via Doctrine. It can connect using an array of parameters directly or load them from a configuration file. It also handles disconnecting from the database.

## [Environment](https://github.com/hermajan/dobine/blob/master/src/Connections/Environment.php)
Class for loading environment variables from a `.env` file using [Dotenv](https://github.com/vlucas/phpdotenv) and choosing the current environment. Supported environments are `development`, `stage` and `production`. The environment is determined from the `APP_ENV` variable or the server name.

## [Parameters](https://github.com/hermajan/dobine/blob/master/src/Connections/Parameters.php)
Class for loading database connection parameters from configuration files. Supported formats are `.ini` and `.neon`. Default values for `driver` (`pdo_mysql`) and `charset` (`utf8`) are set automatically if not provided.
