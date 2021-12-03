### Introduction

cachu is since v3 a **esm-only package**, which means you can only use it Node.js packages with ES syntax.

### Continue using CommonJS

However, we still want to offer you a way to use cachu in CommonJS projects. Just install our CommonJS wrapper using your preferred package manager.

```sh-session
npm i @cachu/cjs
yarn add @cachu/cjs
```

Create a new cache instance as shown below.

```js
const Cachu = require('cachu')

const cache = new Cachu()

(async () => {
  await cache.set(123, 'Hello World')
})
```

Our CJS wrapper also allows you to use **Node.js v14** with cachu.

### Migrate to ES Modules

```js
import Cachu from 'cachu'

const cache = new Cachu()

(async () => {
  await cache.set(123, 'Hello World')
})
```