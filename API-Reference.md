Everything version 2.0.1 exports (the same as 2.0.0), as listed from the installed package with `Object.keys` on both builds and from its declaration files. "Since" is the first version that had it: 1.0.0, 1.1.3 and 1.1.4 were installed from npm and their exports and methods listed the same way. Nothing was added between 1.0.0 and 1.1.4 except the type rename noted below.

## Exports

| Export | Kind | Since | What it is |
|---|---|---|---|
| `default` | class | 1.0.0 | `SeededRandomUtilities` |
| `SeededRandomUtilities` | class | 2.0.0 | The same class as a named export |
| `PRNG` | object and type | 1.0.0 | The algorithm names (see below). A TypeScript enum in 1.x |
| `Rand` | class | 1.0.0 | rand-seed 0.1's generator class, with the same numbers. In 1.x it came from the rand-seed dependency; since 2.0.0 it is part of the package |
| `RandomUtilities` | type | 1.1.4 | The interface the class implements, listing every instance method. 1.0.0 to 1.1.3 exported it as `ISeededRandomUtilities` |
| `Seed` | type | 2.0.0 | `string \| number` |
| `RandomSource` | type | 2.0.0 | `{next(): number}`: anything the constructor can draw from |
| `GeneratorState` | type | 2.0.0 | `{readonly algorithm: PRNG; readonly state: readonly number[]}`, what `getState()` returns |

## PRNG

`PRNG` is a frozen object whose values are plain strings, so `PRNG.sfc32` and `'sfc32'` are interchangeable, also in TypeScript.

| Name | Since | Algorithm |
|---|---|---|
| `sfc32` | 1.0.0 | The default. Chris Doty-Humphrey's Small Fast Counting generator, 128-bit state |
| `mulberry32` | 1.0.0 | Tommy Ettinger's Mulberry32, 32-bit state, with 1.x's counter, which is never wrapped |
| `xoshiro128ss` | 1.0.0 | xoshiro128** version 1.0, as 1.x computed it |
| `mulberry32Reference` | 2.0.0 | Mulberry32 with the reference 32-bit counter |
| `xoshiro128ssReference` | 2.0.0 | xoshiro128** 1.1, the authors' reference |

[Same seed, same sequence](Same-Seed-Same-Sequence#the-five-algorithms) shows how the variants differ.

## The constructor

```ts
new SeededRandomUtilities(seed?: Seed | RandomSource, prng?: PRNG)
```

- `seed`: a string or a finite number (a number is hashed as its string, so `42` and `'42'` match). A `String` object also works. Any object with a `next()` method is used as the source of numbers. Without a seed (`undefined`, or `null` from JavaScript), numbers come from `Math.random()`.
- `prng`: the algorithm, `sfc32` when left out or `null`. It is read, and checked, only when there is a seed to hash.
- Throws `TypeError` for any other seed, or for an unknown algorithm with a seed. The messages are on [Errors and edge cases](Errors-and-Edge-Cases#the-constructor).

## Methods

Ranges are half-open: `[min, max)` includes `min` and excludes `max`. A method with a single number argument reads it as `max`, with `min` 0.

| Method | Since | Returns | Draws |
|---|---|---|---|
| `random()` | 1.0.0 | A number in [0, 1). Bound to the instance, so `rng.random` can be passed around on its own | 1 |
| `getRandom()` | 1.0.0 | The same as `random()` | 1 |
| `getRandomInteger(max)`, `getRandomInteger(min, max)` | 2.0.0 | An integer in [min, max). Bounds that are not integers are rounded inwards | 1 |
| `getRandomIntegerInclusive(max)`, `getRandomIntegerInclusive(min, max)` | 2.0.0 | An integer in [min, max] | 1 |
| `getRandomFloat(max)`, `getRandomFloat(min, max)` | 2.0.0 | `random() * (max - min) + min` | 1 |
| `getRandomBool()` | 1.0.0 | `true` half the time | 1 |
| `getRandomBool(probability)` | 2.0.0 | `true` with that probability, from 0 to 1 | 1 |
| `getRandomChar()` | 1.0.0 | One of 81 characters: a to z, A to Z, 0 to 9 and ``~!@#$%^&()*_+-={}[]`` | 1 |
| `getRandomChar(pool)` | 2.0.0 | One character of `pool`, read by code point, so emoji count as one | 1 |
| `getRandomString(length, pool?)` | 2.0.0 | `length` characters (at most 2^24), each drawn as `getRandomChar(pool)` | `length` |
| `selectRandomElement(array)` | 1.0.0 | One element, or `undefined` for an empty array | 1 to array length |
| `selectUniqueRandomElements(array, picks)` | 1.0.0 | `picks` different elements in their original order (the whole array when `picks` is larger) | up to array length |
| `selectWeightedRandomElement(array, weights)` | 2.0.0 | One element, with probability weight / total. Weight 0 is never chosen | 1 |
| `getUniqueRandomIntegers(amount, max)`, `getUniqueRandomIntegers(amount, min, max)` | 2.0.0 | `amount` different integers from [min, max), in random order (at most 2^24) | `amount` |
| `shuffle(array, copy = true)` | 1.0.0 | The elements in random order: a new array, or the same array shuffled in place when `copy` is `false`. Before 1.1.4 it used `Math.random()` and ignored the seed | array length |
| `shuffle(string)` | 1.0.0 | The characters in random order, as a new string. Since 2.0.0 split by code point; 1.x cut emoji in half | string length |
| `chooseBooleanRandomlyWithProbability(itemCount, picks = 1)` | 1.0.0 | `true` with probability picks / itemCount | 1 |
| `getState()` | 2.0.0 | `{algorithm, state}`, plain data for `fromState`. Throws for a generator without a seed | 0 |

"Draws" is how many numbers a call takes from the sequence, counted with a source that counts its `next()` calls. It matters because every later result depends on it: see [Same seed, same sequence](Same-Seed-Same-Sequence#how-many-numbers-each-call-draws).

## Static members

| Member | Since | What it does |
|---|---|---|
| `SeededRandomUtilities.fromState(state)` | 2.0.0 | A generator that continues exactly where `getState()` was called, in this process or another. Throws `TypeError` for anything else |
| `SeededRandomUtilities.default` | 2.0.0 | The class itself, deprecated: it keeps 1.x code working that wrote `new SeededRandomUtilities.default(seed)` after an `import` (see [Versions and upgrading](Versions-and-Upgrading#importing-1x-from-an-es-module)) |

## Every method once

One generator, seed `'api'`, each method called once in this order:

```js
const rng = new SeededRandomUtilities('api');
console.log(rng.random());
console.log(rng.getRandom());
console.log(rng.getRandomInteger(10));
console.log(rng.getRandomInteger(1, 7));
console.log(rng.getRandomIntegerInclusive(1, 6));
console.log(rng.getRandomFloat(-1, 1));
console.log(rng.getRandomBool());
console.log(rng.getRandomBool(0.9));
console.log(rng.getRandomChar());
console.log(rng.getRandomChar('ACGT'));
console.log(rng.getRandomString(12));
console.log(rng.getRandomString(6, '0123456789abcdef'));
console.log(rng.selectRandomElement(['red', 'green', 'blue']));
console.log(rng.selectUniqueRandomElements(['a', 'b', 'c', 'd', 'e', 'f'], 3));
console.log(rng.selectWeightedRandomElement(['common', 'uncommon', 'rare'], [70, 25, 5]));
console.log(rng.getUniqueRandomIntegers(5, 1, 50));
console.log(rng.shuffle(['a', 'b', 'c', 'd']));
console.log(rng.shuffle('hello'));
console.log(rng.chooseBooleanRandomlyWithProbability(4, 1));
console.log(rng.getState());
```

Output:

```text
0.2225986470002681
0.3113340560812503
7
4
6
0.018493871670216322
false
true
o
A
KW)Js0o2m1{R
5790e7
blue
[ 'b', 'd', 'f' ]
common
[ 5, 21, 29, 28, 9 ]
[ 'c', 'd', 'a', 'b' ]
hlole
false
{
  algorithm: 'sfc32',
  state: [ 1317705181, 2319868396, 1261223227, 2771394675 ]
}
```

Shuffling in place returns the same array:

```js
const rng = new SeededRandomUtilities('api');
const deck = [1, 2, 3, 4, 5];
const same = rng.shuffle(deck, false);
console.log(same === deck, deck);
```

```text
true [ 1, 4, 3, 5, 2 ]
```

Any object with `next()` can be the source. This one steps through 0, 0.25, 0.5, 0.75:

```js
let n = 0;
const steps = {next: () => (n++ % 4) / 4};
const rng = new SeededRandomUtilities(steps);
console.log(rng.random(), rng.random(), rng.getRandomInteger(1, 5), rng.getRandomBool());
```

```text
0 0.25 3 true
```

`Rand` gives the same numbers as the class for the same seed and algorithm:

```js
const rand = new Rand('1234', PRNG.mulberry32);
const rng = new SeededRandomUtilities('1234', PRNG.mulberry32);
console.log(rand.next(), rng.random());
```

```text
0.7808577308896929 0.7808577308896929
```

## Deprecated names

Four 1.x methods remain, with 1.1.4's behaviour for every input, including its argument order `(max, min)`. The CHANGELOG says 3.0.0 removes them, along with the static `default`. Editors strike them through.

| 1.x method | Replacement | Same numbers? |
|---|---|---|
| `getRandomIntegar(max, min = 0)` | `getRandomInteger(min, max)` | Yes |
| `getRandomArbitrary(max, min = 0)` | `getRandomFloat(min, max)` | Yes |
| `getRandomIntInclusive(max, min = 0)` | `getRandomIntegerInclusive(min, max)` | Yes |
| `generateRandomArrayOfUniqueIntegers(amount, maxValue, skipShuffle = false)` | `getUniqueRandomIntegers(amount, 0, maxValue + 1)` | No, a different sequence. The old method shuffles the whole range, so it costs time and memory in proportion to `maxValue` |

Two generators with the same seed, old name on the left, new on the right:

```js
const a = new SeededRandomUtilities('old');
const b = new SeededRandomUtilities('old');
console.log(a.getRandomIntegar(10, 1), b.getRandomInteger(1, 10));
console.log(a.getRandomArbitrary(10, 1), b.getRandomFloat(1, 10));
console.log(a.getRandomIntInclusive(6, 1), b.getRandomIntegerInclusive(1, 6));
console.log(a.generateRandomArrayOfUniqueIntegers(3, 9), b.getUniqueRandomIntegers(3, 0, 10));
```

```text
1 1
9.139566328842193 9.139566328842193
4 4
[ 5, 6, 2 ] [ 3, 9, 1 ]
```

The old names do not check their arguments the way the new ones do: `getRandomIntegar(0, 10)`, with its bounds the wrong way round, returned 9, where `getRandomInteger(5, 1)` throws a `RangeError`. [Errors and edge cases](Errors-and-Edge-Cases#the-deprecated-methods) has the details.
