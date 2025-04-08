# Getting Started

Titanium Indexly is a lightweight, extensible abstraction layer for working with IndexedDB in modern web applications.

## Installation

```bash
npm install titanium-indexly
```

## Initialization

```js
import TitaniumIndexly from "titanium-indexly";

const db = TitaniumIndexly({
  name: "mydb",
  stores: ["users", "products"],
});
```

This creates a local IndexedDB named `mydb` with object stores for `users` and `products`.
