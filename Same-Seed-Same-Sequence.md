A seed fixes every result a generator will give: the same seed, algorithm and calls in the same order give the same values. This page shows how far that goes, with each claim checked against the published 2.0.1 (the same code as 2.0.0), and what breaks it.

## What stays the same

- **Every run.** The [Home](Home) example printed the same four lines twice in a row.
- **Every runtime.** The same example under Node 24.18, Deno 2.9.6 and Bun 1.4.2 printed identical output. The package's CI runs its tests on Node 20, 22, 24 and 26 on Linux, and on Node 24 on Windows and macOS, plus Bun and Deno. Its verify-published workflow runs the published package on the same Node lines on all three systems.
- **Both module systems.** The ES module and CommonJS builds gave the same 1,000 numbers for the same seed.
- **Every version since 1.1.4.** 2.x returns what 1.1.4 returned for every call 1.1.4 handled, apart from three inputs 1.1.4 got wrong. [Versions and upgrading](Versions-and-Upgrading#checked-against-the-recorded-114-results) has the check: 316 of the 322 recorded 1.1.4 cases match exactly, and the other 6 are one of the three. Before 1.1.4, `shuffle` ignored the seed, so no version can repeat a 1.0.0 to 1.1.3 shuffle ([Upgrading from 1.0.0 to 1.1.3](Versions-and-Upgrading#upgrading-from-100-to-113)).

Why engines agree: every number is `k / 2^32` or is built from such numbers with `+`, `-`, `*`, `/`, `Math.floor`, `Math.ceil` and `Math.imul`, which ECMAScript defines exactly. The package uses no `Math.log`, `Math.sin` or similar functions, whose results the standard leaves to each engine. (From the maintainer's research note, `ai-docs/notes/2026-09-25-rand-seed-history-and-the-1-1-4-golden-sequences.md`.)

## Seeds

```js
const first = seed => new SeededRandomUtilities(seed).random();
console.log(first(42) === first('42'));
console.log(first('') === first(''));
console.log(first('') === first(' '));
console.log(first(undefined) === first(undefined));
console.log(first(new String('abc')) === first('abc'));
console.log(first(0.1 + 0.2) === first('0.30000000000000004'));
```

```text
true
true
false
false
true
true
```

- A number is hashed as its string, so `42` and `'42'` give the same sequence, and `0.1 + 0.2` is the seed `'0.30000000000000004'`.
- The empty string is a seed like any other.
- No seed means `Math.random()`, so two unseeded generators differ.
- The seed string is hashed by UTF-16 code units (FNV-1a with a finaliser, the "xfnv1a" of bryc's public-domain ports, per the research note below). `''` and `' '` already start differently.

## The five algorithms

The first three numbers for seed `'1234'` under each algorithm:

```js
for (const algorithm of Object.values(PRNG)) {
	const rng = new SeededRandomUtilities('1234', algorithm);
	console.log(algorithm.padEnd(22), [rng.random(), rng.random(), rng.random()].join(' '));
}
```

```text
sfc32                  0.3111365893855691 0.9887247765436769 0.5898017960134894
mulberry32             0.7808577308896929 0.2775131545495242 0.08979730936698616
xoshiro128ss           0.028131370898336172 0.19379607401788235 0.09212694480083883
mulberry32Reference    0.7808577308896929 0.2775131545495242 0.08979730936698616
xoshiro128ssReference  0.48003580840304494 0.4744740214664489 0.5929719512350857
```

- `sfc32` is the default, and `null` as the algorithm means `sfc32` too (checked: the first number is the same for `undefined`, `null` and `'sfc32'`).
- `mulberry32` and `mulberry32Reference` agree until 1.x's counter stops being exact. Drawing both side by side from seed `'1234'`, the first different number was draw 4,917,760. The README puts it at "about 4.9 million draws".
- `xoshiro128ss` is version 1.0 of xoshiro128**, which scrambled the wrong state word; the authors fixed it in 1.1, which is `xoshiro128ssReference`. They differ from the first number.
- The older variants are kept so that seeds stored with 1.x go on giving the same numbers. For new work the README recommends `sfc32`.

## How many numbers each call draws

A call takes one or more numbers from the sequence. Each later result depends on how many were taken before it, so two programs agree only while they make the same calls in the same order. Counted with a source that counts its `next()` calls:

```js
let draws = 0;
const counted = new Rand('count');
const source = {next() {
	draws++;
	return counted.next();
}};
const rng = new SeededRandomUtilities(source);
```

```text
random()                                     1
getRandomInteger(1, 7)                       1
getRandomFloat(0, 1)                         1
getRandomBool()                              1
getRandomChar()                              1
getRandomString(8)                           8
selectWeightedRandomElement(3 items)         1
getUniqueRandomIntegers(3, 1000)             3
shuffle(10 items)                            10
shuffle("hello")                             5
selectRandomElement(10 items), call 1        10
selectRandomElement(10 items), call 2        2
selectRandomElement(10 items), call 3        3
selectUniqueRandomElements(10 items, 3)      10
chooseBooleanRandomlyWithProbability(4)      1
generateRandomArrayOfUniqueIntegers(3, 9)    20
```

`selectRandomElement` and `selectUniqueRandomElements` walk the array as 1.x did, drawing once per element until they have their picks, so the count varies from call to call. `selectWeightedRandomElement` always draws once.

One extra call early on moves everything after it:

```js
const a = new SeededRandomUtilities('shift');
const b = new SeededRandomUtilities('shift');
b.getRandomBool();
console.log(a.getRandomInteger(100), a.getRandomInteger(100));
console.log(b.getRandomInteger(100), b.getRandomInteger(100));
```

```text
29 28
28 29
```

## Independent streams

Give each part of a program its own generator, with a seed built from one main seed. Drawing more in one part then never changes another:

```js
const world = 'world-42';
const terrain = new SeededRandomUtilities(`${world}:terrain`);
const loot = new SeededRandomUtilities(`${world}:loot`);
const first = terrain.getRandomInteger(100);
loot.getRandomInteger(100);
loot.getRandomInteger(100);
const again = new SeededRandomUtilities(`${world}:terrain`);
console.log(first === again.getRandomInteger(100));
```

```text
true
```

## Saving the position

`getState()` returns plain data. `SeededRandomUtilities.fromState()` continues from exactly that point, in another process or on another machine:

```js
const rng = new SeededRandomUtilities('save-me');
rng.random();
const saved = JSON.stringify(rng.getState());
console.log(saved);
const next = rng.random();
const resumed = SeededRandomUtilities.fromState(JSON.parse(saved));
console.log(resumed.random() === next);
```

```text
{"algorithm":"sfc32","state":[3885599468,4079449797,991524871,3060519520]}
true
```

A generator without a seed, or one drawing from an object passed to the constructor, has no state to export:

```text
TypeError: getState: only a generator created from a seed or a state has a state to export
```

## What breaks the promise

- **A different order or number of calls**, as above. Reproducing a run needs the seed and the same calls in the same order.
- **No seed.** Unseeded generators use `Math.random()`.
- **Another generator library.** rand-seed, where these algorithms came from, changed `xoshiro128ss` in 1.0.1 and 2.0.0 and `sfc32` in 3.0.0, so its newer versions give other numbers for the same seed (maintainer's research note, above). This package keeps 1.1.4's numbers.
- **Float arithmetic you add yourself.** Anything built on `Math.log`, `Math.exp`, `Math.sin` or `Math.cos` (a Gaussian, for example) may differ in the last bits between engines.
- **A future major version**, in principle. The repository's rules say a fix that would change a sequence goes under a new method or `PRNG` name instead.
