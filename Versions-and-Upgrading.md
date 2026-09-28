## Releases

Dates are from the npm registry; weekly downloads are npm's per-version counts for the week to 2026-09-27, read on 2026-09-28.

| Version | Published | Downloads that week | Notes |
|---|---|---|---|
| 2.0.0 | 2026-09-25 | 188 | `latest`. TypeScript rewrite, no dependencies, the same numbers as 1.1.4 |
| 2.0.0-beta.1 | 2026-09-25 | 134 | The release candidate for 2.0.0 |
| 1.1.4 | 2019-11-25 | 88 | The same code as 1.1.3, published again |
| 1.1.3, 1.1.2, 1.1.1, 1.1.0 | 2019-11-24 | 6, 5, 4, 3 | The interface is exported as `RandomUtilities` |
| 1.0.0 | 2019-11-22 | 4 | First release, over rand-seed |

In total: 494 downloads in the month to 2026-09-27 and 4,282 in the year to it. No version is deprecated on npm. `latest` is the only dist-tag. Every 1.x version still installs: 1.0.0 and 1.1.4 were installed on 2026-09-28, and both resolved their `rand-seed` dependency to 0.1.5.

## 1.x to 2.x in short

- **The numbers stay the same.** Every call 1.1.4 handled returns the same thing in 2.0.0, except for three inputs 1.1.4 got wrong (below).
- **New names, `(min, max)` order.** `getRandomInteger`, `getRandomFloat` and `getRandomIntegerInclusive` replace the 1.x names, which took `(max, min)`. The old names still work, deprecated.
- **Node 20 or later.** Only the package root can be imported; deep paths into `dist/` changed.
- **Errors are `TypeError` or `RangeError`**, and more bad arguments throw instead of returning something odd. [Errors and edge cases](Errors-and-Edge-Cases) lists them.

## The same calls in 1.1.4 and 2.0.0

1.1.4 installed from npm today, next to 2.0.0, both seeded `'level-1'`. The old name is on the left and its 2.0.0 replacement on the right; the last line is the deprecated method in both:

```js
const a = new Old('level-1');                      // 1.1.4
const b = new SeededRandomUtilities('level-1');    // 2.0.0
console.log(a.getRandomIntegar(7, 1), b.getRandomInteger(1, 7));
console.log(a.getRandomArbitrary(1, -1), b.getRandomFloat(-1, 1));
console.log(a.getRandomIntInclusive(6, 1), b.getRandomIntegerInclusive(1, 6));
console.log(a.getRandomBool(), b.getRandomBool());
console.log(a.getRandomChar(), b.getRandomChar());
console.log(a.shuffle([1, 2, 3, 4, 5]), b.shuffle([1, 2, 3, 4, 5]));
console.log(a.generateRandomArrayOfUniqueIntegers(3, 9), b.generateRandomArrayOfUniqueIntegers(3, 9));
```

```text
2 2
-0.8846243685111403 -0.8846243685111403
2 2
false false
v v
[ 3, 4, 5, 2, 1 ] [ 3, 4, 5, 2, 1 ]
[ 3, 7, 8 ] [ 3, 7, 8 ]
```

## Checked against the recorded 1.1.4 results

Before 2.0.0 was written, the maintainer recorded what the published 1.1.4 returns: 322 cases covering every method with several argument shapes, three algorithms and seven seeds, in the repository's `test/golden/1.1.4.json`, made by `test/golden/capture-1.1.4.cjs`. For this wiki the same capture script was run again on 2026-09-28, against 1.1.4 and against 2.0.0, both freshly installed from npm, and compared case by case with the recording:

```text
## golden: 1.1.4 today against test/golden/1.1.4.json
322 cases, 322 identical to the golden file

## golden: 2.0.0 today against test/golden/1.1.4.json
322 cases, 316 identical to the golden file
differs: shuffle(["a😀b"]) seed "1234" sfc32
differs: shuffle(["a😀b"]) seed "1234" mulberry32
differs: shuffle(["a😀b"]) seed "1234" xoshiro128ss
differs: shuffle(["a😀b"]) seed "seeded-random-utili sfc32
differs: shuffle(["a😀b"]) seed "seeded-random-utili mulberry32
differs: shuffle(["a😀b"]) seed "seeded-random-utili xoshiro128ss
quirk numberSeed1234EqualsEmptyStringSeed: golden true, now false
quirk numberSeed5678EqualsEmptyStringSeed: golden true, now false
quirk numberSeed0EqualsEmptyStringSeed: golden true, now false
quirk unknownAlgorithmIsDeterministic: golden false, now true
quirk nullAlgorithmIsDeterministic: golden false, now true
quirk arraySeed: golden {"$throws":"t.charCodeAt is not a function"}, now {"$throws":"A seed must be a string or a finite number, not 1234"}

## golden: 2.0.0 today against test/golden/2.0.0.json
150 cases, 150 identical to the golden file
```

What this says:

- 1.1.4 today still gives exactly what it gave when it was recorded, so the recording is a fair stand-in for the old version.
- 2.0.0 matches it in every case but six, and those six are the emoji shuffle, the first exception below. The "quirks" are the recorded odd behaviours, and each difference is one of the listed changes:
  - Number seeds are hashed.
  - An unknown algorithm name now throws. The quirk reads "deterministic" only because both calls throw the same error.
  - `null` as the algorithm now means sfc32.
  - An array seed gets a clearer error.
- The methods new in 2.0.0 still match their own recording, `test/golden/2.0.0.json` (150 cases).

## The three exceptions

### Shuffling a string with emoji

1.1.4 split strings into UTF-16 code units, so a character outside the Basic Multilingual Plane was cut into two halves that could land apart. 2.0.0 splits by character:

```js
const oldResult = new Old('1234').shuffle('a😀b');
const newResult = new SeededRandomUtilities('1234').shuffle('a😀b');
console.log(JSON.stringify(oldResult), [...oldResult].length, oldResult.isWellFormed());
console.log(JSON.stringify(newResult), [...newResult].length, newResult.isWellFormed());
```

```text
"ab\ude00\ud83d" 4 false
"b😀a" 3 true
```

Strings with no such characters shuffle exactly as before.

### Numbers as seeds

In 1.1.4 every number gave the sequence of the empty string. In 2.0.0 a number is hashed as its string:

```js
const first = (Cls, seed) => new Cls(seed).random();
console.log(first(Old, 42), first(Old, 7), first(Old, ''));
console.log(first(SeededRandomUtilities, 42), first(SeededRandomUtilities, '42'));
```

```text
0.3204681423958391 0.3204681423958391 0.3204681423958391
0.8769250644836575 0.8769250644836575
```

Code that seeded 1.x with numbers was getting one fixed sequence, whatever the number. To keep that sequence in 2.0.0, pass `''` as the seed.

### Unknown algorithm names

```js
const old = new Old('1234', 'SFC32');
console.log(old.random() === new Old('1234', 'SFC32').random());
console.log(throws(() => new SeededRandomUtilities('1234', 'SFC32')));
```

```text
false
TypeError: Unknown algorithm "SFC32"; use one of sfc32, mulberry32, xoshiro128ss, mulberry32Reference, xoshiro128ssReference
```

1.1.4 silently fell back to `Math.random()`, so a misspelt name gave unrepeatable numbers. `throws` is the verification script's helper that prints an error's name and message.

## Rare call patterns that changed

- `getRandomBool` and `getRandomChar` now read their first argument. Passed straight to `map`, they receive the element as that argument:

  ```js
  const a = new Old('cb');
  const b = new SeededRandomUtilities('cb');
  console.log([0.1, 0.9].map(a.getRandomBool, a));
  console.log(throws(() => ['x', 'y'].map(b.getRandomBool, b)));
  console.log([0.1, 0.9].map(() => b.getRandomBool()));
  ```

  ```text
  [ false, true ]
  TypeError: getRandomBool: probability must be a number
  [ false, true ]
  ```

  Wrap the call, as in the last line, to get 1.1.4's results.
- `random` is bound to each instance when it is made, so replacing `SeededRandomUtilities.prototype.random` later no longer affects existing instances (CHANGELOG).
- An object with `next()` passed as the seed is used to draw numbers; 1.1.4 hashed it like the empty string, except for rand-seed's own `Rand` (CHANGELOG, and the recorded quirk `randInstanceEqualsStringSeed`).
- `generateRandomArrayOfUniqueIntegers` is deprecated and its replacement draws a different sequence (see [API reference](API-Reference#deprecated-names)).

## Importing 1.x from an ES module

1.1.4 shipped only CommonJS. An `import` of it gets the whole exports object as the default:

```js
import S from 'seeded-random-utilities';   // 1.1.4
console.log(typeof S, typeof S.default);
```

```text
object function
```

So 1.x code under Node's ES module loader had to write `new SeededRandomUtilities.default(seed)`. 2.0.0 keeps that working through the deprecated static `default`. Change it to `new SeededRandomUtilities(seed)`.

## Types

From the 2.0.0 CHANGELOG:

- `PRNG` is an object plus a string union type instead of an enum. `PRNG.sfc32` still works, and so does `'sfc32'`. A `Record<PRNG, …>` or an exhaustive `switch` needs the two new names.
- `selectRandomElement` returns `T | undefined`; `shuffle` returns `string` for a string and `T[]` for an array.
- A class that implements `RandomUtilities` must add the new methods.

1.0.0 exported the interface as `ISeededRandomUtilities` (read from its declaration file); 1.1.0 renamed it `RandomUtilities`, the name 2.0.0 keeps.

## What comes next

The CHANGELOG says 3.0.0 removes the four deprecated methods. The repository's handoff notes add the static `default` to that list. They plan 3.0.0 for after Node 22's end of life on 2027-04-30, with Node 24 as the new minimum. Nothing about 3.0.0 is published yet.
