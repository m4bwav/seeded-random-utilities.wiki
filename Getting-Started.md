Version 2.0.1 needs Node 20 or later (`engines` in the published `package.json`). It has no dependencies, so an install adds one package.

## Install

```sh
npm install seeded-random-utilities
pnpm add seeded-random-utilities
yarn add seeded-random-utilities
bun add seeded-random-utilities
```

All four were run on 2026-09-28 (npm 11.16, pnpm 10.34, yarn 4.18, Bun 1.4.2). In each case the [Home](Home) example printed the same four lines afterwards.

With yarn 4 the default install is Plug'n'Play, which has no `node_modules` folder. There, `node home.mjs` fails with `ERR_MODULE_NOT_FOUND`. Run the script as `yarn node home.mjs`, or set `nodeLinker: node-modules` in `.yarnrc.yml`.

Deno needs no install step. Import with the `npm:` prefix:

```js
import SeededRandomUtilities from 'npm:seeded-random-utilities@2.0.1';
```

`deno run home.mjs` ran it with no permission flags (Deno 2.9.6).

## ES modules and CommonJS

The package ships an ES module build and a CommonJS build. Both export the same four names: `SeededRandomUtilities` (the class), `default` (the same class), `PRNG` and `Rand`.

```js
import SeededRandomUtilities, {PRNG, Rand} from 'seeded-random-utilities';
```

```js
const {SeededRandomUtilities, PRNG, Rand} = require('seeded-random-utilities');
// require('seeded-random-utilities').default is the same class, as in 1.x.
```

Both builds give the same numbers for the same seed; a thousand draws from each were compared. They are two copies of the class, though, so `instanceof` fails across them (see the [FAQ](FAQ#can-i-mix-import-and-require)).

Only the package root and `package.json` can be imported. Deep paths into `dist/` are not part of the package's `exports`.

## TypeScript

The types ship inside the package, one declaration file per build, so nothing else needs installing. This file compiles with TypeScript 6.0.3 under `--strict --module nodenext`:

```ts
import SeededRandomUtilities, {PRNG, type GeneratorState, type Seed} from 'seeded-random-utilities';

const seed: Seed = 42;
const rng = new SeededRandomUtilities(seed, PRNG.mulberry32);
const other = new SeededRandomUtilities('x', 'xoshiro128ssReference');
const item: string | undefined = rng.selectRandomElement(['a', 'b']);
const text: string = rng.shuffle('abc');
const list: number[] = rng.shuffle([1, 2, 3]);
const state: GeneratorState = other.getState();
console.log(item, text, list, state.algorithm);
```

Algorithm names type-check as plain strings too. A misspelt name, or a pick used as if it could never be `undefined`, fails to compile:

```ts
import SeededRandomUtilities from 'seeded-random-utilities';

const rng = new SeededRandomUtilities('x', 'SFC32');
const item: string = rng.selectRandomElement(['a', 'b']);
```

`tsc` prints:

```text
types/wrong.mts(3,44): error TS2345: Argument of type '"SFC32"' is not assignable to parameter of type 'PRNG | undefined'.
types/wrong.mts(4,7): error TS2322: Type 'string | undefined' is not assignable to type 'string'.
  Type 'undefined' is not assignable to type 'string'.
```

A CommonJS TypeScript file (`.cts`) can use `import SeededRandomUtilities = require('seeded-random-utilities')` and then `SeededRandomUtilities.SeededRandomUtilities` and `SeededRandomUtilities.PRNG`; that compiled too.

## Browsers

The README gives the route: a bundler, or the ES module from a CDN such as `https://cdn.jsdelivr.net/npm/seeded-random-utilities@2/+esm`. The code uses nothing from Node or the DOM. Not tested in a browser for this wiki.

## The first call

A generator is an object made from a seed. Each method call takes the next numbers from its sequence:

```js
const rng = new SeededRandomUtilities('level-1');
rng.getRandomInteger(1, 7);   // an integer from 1 to 6
```

With no seed (`new SeededRandomUtilities()`), the numbers come from `Math.random()` and are different every run. [Same seed, same sequence](Same-Seed-Same-Sequence) explains what a seed guarantees, and the [API reference](API-Reference) lists every method.
