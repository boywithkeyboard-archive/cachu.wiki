## Set

Add a new item to the cache.

```js
await set(key, value)
```

## Get

Get the value of an existing item in the cache.

```js
await get(key)
```

## Update

Change the value of an existing item in the cache.

```js
await update(key, value)
```

## View

Get the value of an existing item in the cache without removing any overaged items.

```js
await view(key)
```

## Purge

Remove an existing item from the cache.

```js
await purge(key)
```

## Has Item

Check if the cache contains a specific item.

```js
await has(key)
```

## Prune

Remove all overaged items manually from the cache.

```js
await prune()
```

## Destroy

Reset the cache.

```js
await destroy()
```

## Purge Many

Remove multiple items at once from the cache.

```js
await purgeMany(keys)
```

## Get Many

Get multiple items at once from the cache.

```js
await getItems(keys)
```

## Get Amount of Items

Get the amount of items lying in the cache.

```js
await getAmountOfItems()
```

## Get Items by Condition

Get an array of items by a condition.

```js
await getItemsByCondition(condition)

// e.g.
await getItemsByCondition(i => {
  i[1].startsWith('ok') // the value of the items has to start with 'ok'
})
```

## Purge Items by Condition

Remove all items from the cache that match a certain condition.

```js
await purgeItemsByCondition(condition)

// e.g.
await purgeItemsByCondition(i => {
  i[2] > 600000 // the timestamp of the items has to be bigger than 600000
})
```

## Get Values of Items

Get an array of all item values from the cache.

```js
await getValuesOfItems()
```

## Get Keys of Items

Get an array of all item keys from the cache.

```js
await getKeysOfItems()
```

## Each

Similar to JavaScript's `.forEach()`. Iterate over all items and perform a certain action.

```js
await each(action) // action should be async
```