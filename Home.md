# Dobine

<p id="wiki-perex">Dobine is a lightweight library providing useful extensions, traits, and utilities for <a href="https://www.doctrine-project.org/">Doctrine ORM/DBAL</a>, designed to speed up the development of PHP applications.</p>

## Installation

Install the package via [Composer](https://getcomposer.org):

```bash
composer require hermajan/dobine
```

## Documentation

Explore the library features by category:

### 🏗️ Foundation
*   **[Entities](Entities.md)**: Base entity classes (`BaseEntity`, `DobineEntity`) and property accessors.
*   **[Properties (Traits)](Properties.md)**: A rich set of traits for common entity behaviors:
    *   **Identifiers**: `Id`, `IdBig`, `Identable`
    *   **Behaviors**: `Sluggable`, `Sortable`, `Treeable`, `Localable`, `Iconable`, `Textable`
    *   **Timestamps**: `Creatable` (created at), `Dateable` (updated at)
    *   **Knp Integration**: `Translatable` support.
*   **[Attributes](Attributes.md)**: Custom PHP attributes for entity configuration.

### 💾 Database & Mapping
*   **[Types](Types.md)**: Custom DBAL mapping types like `EnumType` and `ArrayWithNullType`.
*   **[Connections](Connections.md)**: Tools for managing database connections and parameters.
*   **[Subscribers](Subscribers.md)**: Event subscribers for Doctrine, such as `TablePrefixSubscriber`.

### 🛠️ Application Logic & Helpers
*   **[Facades](Facades.md)**: Base facade classes for implementing the service layer.
*   **[Pagination](Pagination.md)**: Simple tools for handling result pagination.
*   **[Utils](Utils.md)**: General-purpose string and data utilities used across the library.

## Framework Integration

Dobine is framework-agnostic but provides specific configuration examples for:
*   **[Symfony](Types.md#symfony)**: Configuration via `doctrine.yaml`.
*   **[Nette (Nettrine)](Types.md#enumtype)**: Configuration via `.neon` files.

---

*Found a bug or have a suggestion? Feel free to open an issue or a pull request on [GitHub](https://github.com/hermajan/dobine).*
