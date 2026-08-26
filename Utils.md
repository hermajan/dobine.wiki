<i id="wiki-icon">🛠️</i>
<p id="wiki-perex">Utility classes with helper methods for string manipulation using <a href="https://symfony.com/doc/current/components/string.html">Symfony String</a> component.</p>

## [Strings](https://github.com/hermajan/dobine/blob/master/src/Utils/Strings.php)
Class with static methods for string transformations.

### identify
Converts a given string into a camelCase identifier. Uses `UnicodeString` from Symfony to trim, convert to camelCase and transliterate to ASCII.

### slugify
Converts a given string into a URL-friendly slug format. It splits the string by `/` delimiter, slugifies each segment using `AsciiSlugger` and joins them back together. A leading slash is removed before processing.
