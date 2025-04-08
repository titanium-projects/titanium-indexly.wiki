# Advanced Usage

## Handle Missing Stores

If you access `db.orders` but didn't define it in `stores`, an empty safe handler returns.

## Proxy Interception

TitaniumIndexly uses Proxy to dynamically build access per store. If the store isn't defined, you'll get a warning and no action.

## Auto-Upgrade

When in dynamic mode, it auto-calculates if a new store is added and increases version accordingly.
