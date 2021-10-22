### Set Item

Add a new item to the cache.

```js
await setItem(key, value, maxAge)
```

### Get Item

Get the value of an existing item in the cache.

```js
await getItem(key)
```

### Update Item

Change the value of an existing item in the cache.

```js
await updateItem(key, value)
```

### View Item

Get the value of an existing item in the cache without removing any overaged items.

```js
await viewItem(key)
```

### Delete Item

Remove an existing item from the cache.

```js
await deleteItem(key)
```

### Has Item

Check if a specific item exists in the cache.

```js
await viewItem(key)
```

### Prune

Remove all overaged items manually from the cache.

```js
await prune()
```

### Purge

Reset the cache.

```js
await purge()
```

### Get Items

Get an array of all items from the cache.

```js
await getItems()
```

### Get Amount of Items

Get the size of the cache.

```js
await getAmountOfItems()
```

### Get Items by Condition

Get an array of items by a condition.

```js
await getItemsByCondition(condition)

// e.g.
await getItemsByCondition(async i => {
  i.key === 123
})
```

### Purge Items by Condition

Remove all items from the cache that match a certain condition.

```js
await purgeItemsByCondition(condition)

// e.g.
await purgeItemsByCondition(async i => {
  i.createdAt > 600000
})
```

### Get Values of Items

Get an array of all item values from the cache.

```js
await getValuesOfItems()
```

### Get Keys of Items

Get an array of all item keys from the cache.

```js
await getKeysOfItems()
```