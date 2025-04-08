# Querying Data

## Select Single Record

```js
db.users.get(1).then(console.log);
```

## Select All Records

```js
db.users.getAll().then(console.log);
```

## Conditional Selection

```js
db.products.where(p => p.price > 100).then(console.log);
```

## With Options

```js
db.products.where(p => p.year > 2020, {
  sortBy: "price",
  limit: 10,
  offset: 5,
});
```

## Count Records

```js
db.users.count().then(console.log);
```
