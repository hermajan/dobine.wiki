<i id="wiki-icon">🕹️</i>
<p id="wiki-perex">How to use package.</p>

## 📚 Documentation

Explore the library features by category:

### 🏗️ Foundation
*   **[Entities](./Entities)**: Base entity classes (`BaseEntity`, `DobineEntity`) and property accessors.
*   **[Properties (Traits)](Properties)**: A rich set of traits for common entity behaviors:
    *   **Identifiers**: `Id`, `IdBig`, `Identable`
    *   **Behaviors**: `Sluggable`, `Sortable`, `Treeable`, `Localable`, `Iconable`, `Textable`
    *   **Timestamps**: `Creatable` (created at), `Dateable` (updated at)
    *   **Knp Integration**: `Translatable` support.
*   **[Attributes](Attributes)**: Custom PHP attributes for entity configuration.

### 💾 Database & Mapping
*   **[Types](Types)**: Custom DBAL mapping types like `EnumType` and `ArrayWithNullType`.
*   **[Connections](Connections)**: Tools for managing database connections and parameters.
*   **[Subscribers](Subscribers)**: Event subscribers for Doctrine, such as `TablePrefixSubscriber`.

### 🛠️ Application Logic & Helpers
*   **[Facades](Facades)**: Base facade classes for implementing the service layer.
*   **[Pagination](Pagination)**: Simple tools for handling result pagination.
*   **[Utils](Utils)**: General-purpose string and data utilities used across the library.

## ⚙️ Framework Integration

Dobine is framework-agnostic but provides specific configuration examples for:
*   **[Symfony](Types#symfony)**: Configuration via `doctrine.yaml`.
*   **[Nette (Nettrine)](Types#enumtype)**: Configuration via `.neon` files.
