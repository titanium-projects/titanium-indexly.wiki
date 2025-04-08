# API Reference

## Store Actions

Each store exposes:

- `add(value)`
- `put(value)`
- `delete(id)`
- `get(id)`
- `getAll()`
- `clear()`
- `where(fn, options)`
- `count()`

## Dynamic vs Static Versioning

- **Static**: You pass `version: 2` in init config.
- **Dynamic**: If `version` is omitted, it checks current DB and upgrades if new stores are defined.

## Deleting Stores

Pass `dropStores: ['oldStore']` to remove object stores on upgrade.
