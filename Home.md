seeded-random-utilities gives you seeded random numbers, integers, booleans, characters, strings, picks, weighted picks and shuffles. The same seed gives the same results on every run, in Node, Deno and Bun, from `import` or `require`, and in every version since 1.0. It has no dependencies. It is not for security: a seed, or a few outputs, give away the whole sequence.

```sh
npm install seeded-random-utilities
```

```js
import SeededRandomUtilities from 'seeded-random-utilities';

const rng = new SeededRandomUtilities('level-1');

console.log(rng.getRandomInteger(1, 7));
console.log(rng.selectRandomElement(['sword', 'shield', 'potion']));
console.log(rng.shuffle([1, 2, 3, 4, 5]));
console.log(rng.getRandomString(8));
```

Every run prints:

```text
2
sword
[ 5, 3, 4, 1, 2 ]
x3vSP91n
```

That output is exact. It came from 2.0.1 run twice under Node 24, once as CommonJS, and under Deno 2.9 and Bun 1.4, and all five runs printed the same four lines. Change the seed and every line changes.

## The pages

- [Getting started](Getting-Started): installing with npm, pnpm, yarn, Bun or Deno, `import` and `require`, TypeScript, the first call.
- [API reference](API-Reference): every export and method, what each returns and throws, and the version that added it. The old 1.x names are there with their replacements.
- [Same seed, same sequence](Same-Seed-Same-Sequence): what a seed promises across runs, runtimes, module systems and versions, how many numbers each method draws, and what breaks the promise.
- [Errors and edge cases](Errors-and-Edge-Cases): every error message, and what odd inputs return.
- [Recipes](Recipes): dice, loot tables, card decks, save games, daily seeds, sampling, tests.
- [Versions and upgrading](Versions-and-Upgrading): every release, and moving from 1.x to 2.x, checked against the recorded 1.1.4 results.
- [FAQ](FAQ): short answers, with links to the detail.
- [Development](Development): building, testing and releasing the package.

## Elsewhere

- [README](https://github.com/m4bwav/seeded-random-utilities#readme) and [CHANGELOG](https://github.com/m4bwav/seeded-random-utilities/blob/master/CHANGELOG.md)
- [seeded-random-utilities on npm](https://www.npmjs.com/package/seeded-random-utilities)
- [Issues](https://github.com/m4bwav/seeded-random-utilities/issues), and [SECURITY.md](https://github.com/m4bwav/seeded-random-utilities/blob/master/SECURITY.md) for security reports

The current version is 2.0.1, published on 2026-09-29. It has the same code and gives the same numbers as 2.0.0.
