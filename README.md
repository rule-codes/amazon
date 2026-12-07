# amazon

Shared root namespace for Amazon's documents. It declares `Amazon` and nothing else; a package named `amazon-x` extends it with `Amazon.X`.

## Laws

- `Amazon` is an uninhabited namespace. A package named `amazon-x` declares `Amazon.X` beneath it and depends on this package.
