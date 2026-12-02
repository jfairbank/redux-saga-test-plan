# Using your test runner

A `testSaga` assertion runs as you step through the generator. An `expectSaga` assertion settles when the promise returned by `.run()` settles. Give that promise to the runner so a late assertion failure is reported by the test that started the saga.

## A shared test case

In an empty Node project, install `redux-saga@1` and `redux-saga-test-plan@4`. Save the common check below alongside the test file for your runner. It first checks the effects in order, then dispatches a real action and checks the resulting `put` with Redux Saga's runtime.

**`check-batch.cjs`**

```js
const { put, take } = require('redux-saga/effects');
const { expectSaga, testSaga } = require('redux-saga-test-plan');

function* countBatch() {
  const { items } = yield take('BATCH');
  yield put({ type: 'COUNTED', count: items.length });
}

module.exports = async function checkBatch() {
  const action = { type: 'BATCH', items: ['ink', 'paper'] };

  testSaga(countBatch)
    .next().take('BATCH')
    .next(action).put({ type: 'COUNTED', count: 2 })
    .next().isDone();

  await expectSaga(countBatch)
    .put({ type: 'COUNTED', count: 2 })
    .dispatch(action)
    .run();
};
```

To verify the runner catches asynchronous failures, change only the number in the `expectSaga` assertion to `3` and rerun. The generator still puts `2` and the command should exit with a failure. Change it back to `2` to restore the passing case.

## Jest, Mocha and Jasmine

All three runners provide a global `it` and wait for the promise returned by its callback. In a CommonJS project they can run this same file.

**`bdd.test.js`**

```js
const checkBatch = require('./check-batch.cjs');

it('counts the received items', () => checkBatch());
```

| Runner | Install in the example project | Run this file |
| --- | --- | --- |
| Jest | `npm install --save-dev jest` | `npx jest --runInBand bdd.test.js` |
| Mocha | `npm install --save-dev mocha` | `npx mocha bdd.test.js` |
| Jasmine | `npm install --save-dev jasmine` | `npx jasmine bdd.test.js` |

## Tape

Tape's `end(error)` records the rejected promise as a failed assertion and ends the test. Install `tape` as a development dependency, then run `node tape.test.cjs`.

**`tape.test.cjs`**

```js
const test = require('tape');
const checkBatch = require('./check-batch.cjs');

test('counts the received items', t => {
  checkBatch().then(() => t.end(), error => t.end(error));
});
```

## AVA

Install `ava` as a development dependency and run `npx ava ava.test.mjs`. AVA expects the test to make an assertion. Record it after both saga checks succeed. A rejection before that point fails the test.

**`ava.test.mjs`**

```js
import test from 'ava';
import checkBatch from './check-batch.cjs';

test('counts the received items', async t => {
  await checkBatch();
  t.pass();
});
```

## Node's test runner and Vitest

Node 18 and later can run the check with `node --test node.test.cjs`. Node provides the runner, so the only packages needed are the two saga packages.

**`node.test.cjs`**

```js
const { test } = require('node:test');
const checkBatch = require('./check-batch.cjs');

test('counts the received items', () => checkBatch());
```

For Vitest, install `vitest` as a development dependency and run `npx vitest run vitest.test.mjs`. Importing `it` explicitly also works when Vitest globals are disabled.

**`vitest.test.mjs`**

```js
import { it } from 'vitest';
import checkBatch from './check-batch.cjs';

it('counts the received items', () => checkBatch());
```
