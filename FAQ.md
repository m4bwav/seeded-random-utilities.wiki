The repository has no issues yet (checked 2026-09-29), so these are the questions the README, the changelog and the checks for this wiki raise. Open an [issue](https://github.com/m4bwav/seeded-random-utilities/issues) for anything missing.

## Can I use it for passwords, tokens or game money?

No. Anyone who learns the seed, or sees a few outputs, can compute the whole sequence. Use `crypto.getRandomValues()` for anything that must stay secret, as the README says.

## Will my numbers change when I upgrade?

Not within 2.x. The repository's rules say a fix that would change a sequence goes under a new name. Its tests hold every release to 507 cases recorded from the published 2.0.0. From 1.1.4 to 2.x they stay the same except for number seeds, emoji in shuffled strings, and misspelt algorithm names. [Versions and upgrading](Versions-and-Upgrading#the-three-exceptions) has all three, with a check against the recorded 1.1.4 results. Coming from 1.0.0 to 1.1.3, every shuffle changes, and so does every number drawn after one. Those versions shuffled with `Math.random()` ([Upgrading from 1.0.0 to 1.1.3](Versions-and-Upgrading#upgrading-from-100-to-113)).

## I seeded 1.x with a number and 2.0 gives different results. Why?

1.1.4 ignored numeric seeds: every number gave the sequence of the empty string. 2.0.0 hashes the number as its string. Pass `''` to get the old sequence back.

## Can I use a Date as the seed?

Not directly; a `Date` throws a `TypeError`. Pass a string or a number made from it:

```js
const when = new Date('2026-09-28T12:00:00Z');
try {
	new SeededRandomUtilities(when);
} catch (error) {
	console.log(error.name);
}

console.log(new SeededRandomUtilities(when.toISOString()).getRandomInteger(100));
console.log(new SeededRandomUtilities(when.getTime()).getRandomInteger(100));
```

```text
TypeError
44
18
```

For "the same result all day", seed with the date part only; see [Recipes](Recipes#a-puzzle-of-the-day).

## Can I mix import and require?

Yes for numbers, not for `instanceof`. The two builds give the same numbers, but each has its own copy of the class. A state from one resumes in the other, since it is plain data:

```js
const fromImport = new esm.SeededRandomUtilities('x');
console.log(fromImport instanceof cjs.SeededRandomUtilities, fromImport instanceof esm.SeededRandomUtilities);
console.log(cjs.SeededRandomUtilities.fromState(fromImport.getState()).random() === fromImport.random());
```

```text
false true
true
```

(`esm` is the `import`ed module and `cjs` the `require`d one.) This only matters when one program loads the package both ways.

## Why does rand-seed give different numbers for the same seed?

This package's generators came from rand-seed 0.1, which 1.x depended on. rand-seed changed `xoshiro128ss` in 1.0.1 and 2.0.0 and `sfc32` in 3.0.0, so its current versions disagree with this package. `mulberry32` never changed. [Same seed, same sequence](Same-Seed-Same-Sequence#what-breaks-the-promise) has more.

## Which algorithm should I use?

`sfc32`, the default, for new work. The others exist so seeds stored with 1.x keep their numbers; `mulberry32Reference` and `xoshiro128ssReference` are the corrected forms of the 1.x variants. See [the five algorithms](Same-Seed-Same-Sequence#the-five-algorithms).

## Is there a normal (Gaussian) distribution?

No. The package offers uniform numbers, integers, weighted picks and shuffles. A Gaussian built on `Math.log` and `Math.cos` may differ in its last bits between JavaScript engines, which is why the maintainer's notes leave it out.

## Why did adding one call change every later number?

Every call takes numbers from one sequence, and some take more than one. [Same seed, same sequence](Same-Seed-Same-Sequence#how-many-numbers-each-call-draws) lists how many each method draws. Use a separate generator per part of the program to keep them apart.

## Does it work in the browser, Deno, Bun and workers?

Deno 2.9 and Bun 1.4 ran the examples for this wiki with identical output, and the package's CI tests both. The code uses no Node or DOM APIs; browsers were not tested for this wiki (see [Getting started](Getting-Started#browsers)).

## How do I reproduce a failing randomized test?

Print the seed with the failure, then run again with that seed. [Recipes](Recipes#random-test-data-you-can-reproduce) shows the pattern.
