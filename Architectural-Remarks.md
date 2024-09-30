### Domain layer
- The library has many `Document`, `Patron`, and `Staff`, each persisted by a repository.
- A `Document` contains an ID, its own data, and e.g. `Collection<Patron>` that is updated whenever a `Patron` borrow/return that `Document`.
- A `Patron` contains an ID, its own data, and a `Collection<Document>` that is updated whenever that `Patron` borrow/return a `Document`.
- A `Staff` contains an ID, its own data, and perhaps additional statistics.
> Note that one-to-many and many-to-many relationships are denoted in the Domain layer and implemented in the Use Cases layer.

### Use Cases layer

### Infrastructures layer

### Configurations layer