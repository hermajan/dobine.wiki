Utility classes with helper methods for string manipulation using [Symfony String](https://symfony.com/doc/current/components/string.html) component.

## [Strings](https://github.com/hermajan/dobine/blob/master/src/Utils/Strings.php)
Class with static methods for string transformations.

### identify
Converts a given string into a camelCase identifier. Uses `UnicodeString` from Symfony to trim, convert to camelCase and transliterate to ASCII.

### slugify
Converts a given string into a URL-friendly slug format. It splits the string by `/` delimiter, slugifies each segment using `AsciiSlugger` and joins them back together. A leading slash is removed before processing.
