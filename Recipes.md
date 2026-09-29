Each recipe runs as shown against 2.0.1, with `import SeededRandomUtilities from 'seeded-random-utilities';` at the top, and prints what is shown under it. The seeds are part of each recipe: change one and the output changes.

## Roll dice

```js
const rng = new SeededRandomUtilities('dice');
const roll = (count, sides) => Array.from({length: count}, () => rng.getRandomIntegerInclusive(1, sides));
const rolls = roll(3, 6);
console.log(rolls, rolls.reduce((a, b) => a + b, 0));
console.log(roll(1, 20));
```

```text
[ 2, 3, 1 ] 6
[ 1 ]
```

## A loot table

`selectWeightedRandomElement` takes the items and their weights as two arrays of the same length, and draws once:

```js
const rng = new SeededRandomUtilities('chest-17');
const table = [
	{item: 'gold', weight: 60},
	{item: 'potion', weight: 30},
	{item: 'ring', weight: 9},
	{item: 'dragon egg', weight: 1},
];
const drop = () => rng.selectWeightedRandomElement(table, table.map(row => row.weight)).item;
console.log(Array.from({length: 8}, drop));
```

```text
[
  'gold', 'gold',
  'gold', 'gold',
  'gold', 'gold',
  'gold', 'potion'
]
```

## Shuffle and deal a deck

```js
const rng = new SeededRandomUtilities('game-8812');
const suits = ['♠', '♥', '♦', '♣'];
const ranks = ['A', '2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K'];
const deck = rng.shuffle(suits.flatMap(suit => ranks.map(rank => rank + suit)));
console.log(deck.slice(0, 5).join(' '), '|', deck.slice(5, 10).join(' '));
```

```text
9♣ 5♦ J♦ A♦ J♠ | 4♥ 8♥ 2♦ 10♠ Q♦
```

Storing the seed `'game-8812'` is enough to replay the whole game, as long as the calls happen in the same order.

## Save and resume a game

Store the generator's state with the rest of the save. It is plain JSON:

```js
const rng = new SeededRandomUtilities('campaign-3');
rng.getRandomInteger(100);
const save = JSON.stringify({level: 4, rng: rng.getState()});
const expected = [rng.getRandomInteger(100), rng.getRandomInteger(100)];
const loaded = JSON.parse(save);
const resumed = SeededRandomUtilities.fromState(loaded.rng);
console.log(save);
console.log([resumed.getRandomInteger(100), resumed.getRandomInteger(100)], expected);
```

```text
{"level":4,"rng":{"algorithm":"sfc32","state":[1767422353,3670926543,3158750813,2851291731]}}
[ 93, 13 ] [ 93, 13 ]
```

## A puzzle of the day

Seed with the date, so everyone gets the same puzzle all day. Use the UTC date string: the whole day maps to one seed.

```js
const daily = date => new SeededRandomUtilities(`daily:${date.toISOString().slice(0, 10)}`);
const today = new Date('2026-09-28T09:00:00Z');
const later = new Date('2026-09-28T23:00:00Z');
console.log(daily(today).getRandomInteger(1000), daily(later).getRandomInteger(1000));
```

```text
754 754
```

## Sample without replacement

`selectUniqueRandomElements` keeps the original order; `getUniqueRandomIntegers` returns them in random order and costs the same for a huge range as a small one:

```js
const rng = new SeededRandomUtilities('survey');
const people = ['Ada', 'Ben', 'Cy', 'Dee', 'Eve', 'Fay', 'Gus', 'Hal'];
console.log(rng.selectUniqueRandomElements(people, 3));
console.log(rng.getUniqueRandomIntegers(3, 1_000_000_000));
```

```text
[ 'Ben', 'Eve', 'Hal' ]
[ 392127638, 955798540, 528622595 ]
```

## Seed code that takes a Math.random-style function

`rng.random` is bound to its generator, so it can be passed on its own:

```js
const rng = new SeededRandomUtilities('jitter');
const jitter = (value, random = Math.random) => value + ((random() - 0.5) * 0.1);
console.log(jitter(1, rng.random), jitter(1, rng.random));
```

```text
1.0192600812064483 1.037283293157816
```

The same works with `Array.from`:

```js
const rng = new SeededRandomUtilities('bound');
const {random} = rng;
console.log(Array.from({length: 3}, random));
```

```text
[ 0.7458354958798736, 0.3505882481113076, 0.15064405417069793 ]
```

## Random test data you can reproduce

Pick a seed per test run and print it, so a failure can be replayed with the same input:

```js
const seed = 'run-2026-09-28';
const rng = new SeededRandomUtilities(seed);
const input = rng.getUniqueRandomIntegers(5, 100);
console.log(`seed ${seed}:`, input);
```

```text
seed run-2026-09-28: [ 24, 39, 5, 79, 37 ]
```

Identifiers for fixtures, which do not need to be secret:

```js
const rng = new SeededRandomUtilities('fixtures');
console.log(Array.from({length: 3}, () => rng.getRandomString(6, 'abcdefghijklmnopqrstuvwxyz0123456789')));
```

```text
[ 'mpdwbb', 'qhe7dw', '84tjr1' ]
```

For anything that must stay secret (tokens, passwords, keys), use `crypto.getRandomValues()` instead: a seeded sequence can be recomputed by anyone who learns the seed.

## Separate streams for separate parts

See [Same seed, same sequence](Same-Seed-Same-Sequence#independent-streams): one generator per part of the program, each seeded from a main seed, so drawing more in one part leaves the others alone.
