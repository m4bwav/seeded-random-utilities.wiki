Every error 2.0.1 throws (the same as 2.0.0), with its exact message, and what the odd inputs that do not throw return. All of it was printed by the published package. Errors are `TypeError` for a value of the wrong kind and `RangeError` for a value out of range. Most messages start with the method's name. The constructor's do not, and neither do the three kept from 1.1.4, which start with "Parameter".

## The constructor

```text
new SeededRandomUtilities('x', 'SFC32')
  TypeError: Unknown algorithm "SFC32"; use one of sfc32, mulberry32, xoshiro128ss, mulberry32Reference, xoshiro128ssReference
new SeededRandomUtilities(['x'])
  TypeError: A seed must be a string or a finite number, not x
new SeededRandomUtilities(NaN)
  TypeError: A seed must be a string or a finite number, not NaN
new SeededRandomUtilities({})
  TypeError: A seed must be a string or a finite number, not [object Object]
new Rand('x', 'nope')
  TypeError: Unknown algorithm "nope"; use one of sfc32, mulberry32, xoshiro128ss, mulberry32Reference, xoshiro128ssReference
```

- Algorithm names are case-sensitive.
- An array seed's message shows the array joined with commas (`not x` for `['x']`), which can look like a string was refused. A `Date` is refused too; its message contains the date in the local time zone. [FAQ](FAQ#can-i-use-a-date-as-the-seed) shows what to pass instead.
- Without a seed the algorithm is not read at all, so `new SeededRandomUtilities(undefined, 'nope')` does not throw and draws from `Math.random()`, as in 1.1.4.

## Ranges

```text
getRandomInteger(5, 1)
  RangeError: getRandomInteger: there is no integer n with 5 <= n < 1 (bounds are rounded inwards)
getRandomInteger(1.2, 1.8)
  RangeError: getRandomInteger: there is no integer n with 2 <= n < 1 (bounds are rounded inwards)
getRandomInteger(0)
  RangeError: getRandomInteger: there is no integer n with 0 <= n < 0 (bounds are rounded inwards)
getRandomInteger(1, Infinity)
  TypeError: getRandomInteger: min and max must be finite numbers
getRandomInteger(0, 2 ** 33)
  RangeError: getRandomInteger: the range holds 8589934592 integers, more than the 2^32 that one draw can reach
getRandomInteger(2 ** 53, 2 ** 53 + 10)
  RangeError: getRandomInteger: the range must lie between -(2^53 - 1) and 2^53 - 1
getRandomIntegerInclusive(3, 2)
  RangeError: getRandomIntegerInclusive: there is no integer n with 3 <= n <= 2 (bounds are rounded inwards)
getRandomFloat(1, 0)
  RangeError: getRandomFloat: cannot draw from 1 to 0
getRandomFloat(-Number.MAX_VALUE, Number.MAX_VALUE)
  RangeError: getRandomFloat: cannot draw from -1.7976931348623157e+308 to 1.7976931348623157e+308
getRandomFloat('1')
  TypeError: getRandomFloat: min and max must be finite numbers
```

Bounds that are not integers are rounded inwards (`Math.ceil` of `min`, `Math.floor` of `max`), which is why `getRandomInteger(1.2, 1.8)` reports the range 2 to 1. `getRandomFloat` accepts an empty range: `getRandomFloat(5, 5)` returns 5.

## Probabilities, pools and lengths

```text
getRandomBool(2)
  RangeError: getRandomBool: probability must be from 0 to 1, not 2
getRandomBool('0.5')
  TypeError: getRandomBool: probability must be a number
getRandomChar('')
  RangeError: getRandomChar: pool must not be empty
getRandomChar(42)
  TypeError: getRandomChar: pool must be a string
getRandomString(-1)
  RangeError: getRandomString: length must be a whole number from 0 to 2^24
getRandomString(2 ** 25)
  RangeError: getRandomString: length must be a whole number from 0 to 2^24
```

## Picks and shuffles

```text
selectRandomElement(null)
  TypeError: Parameter source is not set
selectUniqueRandomElements([1], -1)
  RangeError: Parameter picks cannot be negative
selectWeightedRandomElement(['a'], [1, 2])
  RangeError: selectWeightedRandomElement: source and weights must have the same length
selectWeightedRandomElement(['a', 'b'], [0, 0])
  RangeError: selectWeightedRandomElement: the weights must add up to more than 0
selectWeightedRandomElement(['a'], [-1])
  RangeError: selectWeightedRandomElement: every weight must be a finite number of 0 or more
selectWeightedRandomElement('ab', [1, 1])
  TypeError: selectWeightedRandomElement: source and weights must be arrays
getUniqueRandomIntegers(11, 10)
  RangeError: getUniqueRandomIntegers: cannot pick 11 different integers from a range that holds 10
getUniqueRandomIntegers(1.5, 10)
  RangeError: getUniqueRandomIntegers: amount must be a whole number from 0 to 2^24
generateRandomArrayOfUniqueIntegers(-1, 3)
  RangeError: Parameter amount cannot be negative
```

Weights that are each finite but add up to more than `Number.MAX_VALUE` overflow to `Infinity`, and get the same message as weights that add up to 0:

```js
const rng = new SeededRandomUtilities('errors');
console.log(throws(() => rng.selectWeightedRandomElement(['a', 'b'], [Number.MAX_VALUE, Number.MAX_VALUE])));
```

```text
RangeError: selectWeightedRandomElement: the weights must add up to more than 0
```

`throws` is the verification script's helper that prints an error's name and message.

## Saved state

```text
SeededRandomUtilities.fromState({})
  TypeError: fromState: expected an object that getState() returned
SeededRandomUtilities.fromState({algorithm: 'sfc32', state: [0, 0, 0, 0]})
  returned SeededRandomUtilities { random: [Function: bound random] }
new SeededRandomUtilities(new Rand('x')).getState()
  TypeError: getState: only a generator created from a seed or a state has a state to export
```

`fromState` checks the object's shape, not where it came from, so a hand-made state of four zeros is accepted.

## Odd inputs that do not throw

Each call on one generator, seed `'edge'`, in this order:

```text
selectRandomElement([])
  returned undefined
selectUniqueRandomElements([1, 2, 3], 5)
  returned [ 1, 2, 3 ]
selectUniqueRandomElements([1, 2, 3], 0)
  returned []
selectWeightedRandomElement(['a', 'b', 'c'], [0, 1, 0])
  returned 'b'
getRandomInteger(1.5, 4.5)
  returned 3
getRandomInteger(-3, -1)
  returned -2
getRandomIntegerInclusive(7, 7)
  returned 7
getRandomFloat(5, 5)
  returned 5
getRandomBool(0)
  returned false
getRandomBool(1)
  returned true
getRandomString(0)
  returned ''
getRandomString(4, '🎲🃏')
  returned '🃏🃏🎲🃏'
getUniqueRandomIntegers(0, 10)
  returned []
getUniqueRandomIntegers(3, 3)
  returned [ 1, 2, 0 ]
shuffle('')
  returned ''
shuffle(null)
  returned null
shuffle([])
  returned []
shuffle('a😀b')
  returned 'b😀a'
chooseBooleanRandomlyWithProbability(3, 0)
  returned false
chooseBooleanRandomlyWithProbability(4, 4)
  returned true
```

- `getRandomBool(0)` is never `true` and `getRandomBool(1)` always is: the method returns `random() >= 1 - probability`.
- A pool or a string is read by code point, so an emoji is one character.
- `shuffle` returns `null`, `undefined` and the empty string as they are, as 1.1.4 did.

## A tiny float range can return max

`getRandomFloat` computes `random() * (max - min) + min`, as 1.x did. When the range is tiny next to its bounds, rounding can land on `max`, which the range excludes:

```js
const rng = new SeededRandomUtilities('tiny');
const max = 1 + Number.EPSILON;
const hits = Array.from({length: 100}, () => rng.getRandomFloat(1, max)).filter(x => x === max).length;
console.log(`${hits} of 100 draws returned max`);
```

```text
58 of 100 draws returned max
```

## The deprecated methods

The four 1.x names keep 1.1.4's behaviour for every input, which includes accepting what the new names refuse:

```text
getRandomIntegar(0, 10) (deprecated, reversed bounds)
  returned 9
getRandomIntegar(5, 5) (deprecated, empty range)
  returned 5
generateRandomArrayOfUniqueIntegers(10, 3)
  returned [ 0, 1, 3, 2 ]
generateRandomArrayOfUniqueIntegers(3, 9, true)
  returned [ 0, 3, 4 ]
```

`getRandomIntegar(5, 5)` returns 5 although the range [5, 5) is empty. `generateRandomArrayOfUniqueIntegers(10, 3)` returns all four integers from 0 to 3 when asked for ten, and with `skipShuffle` set it returns them in ascending order. (These results continue the same `'edge'` generator as the list above.)
