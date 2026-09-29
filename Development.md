How the package is built, tested and released. The rules live in the repository's [AGENTS.md](https://github.com/m4bwav/seeded-random-utilities/blob/master/AGENTS.md); the maintainer's notes, decisions and plans are under [ai-docs](https://github.com/m4bwav/seeded-random-utilities/tree/master/ai-docs).

## The rule that matters most

Same seed, same sequence. A seeded call returns exactly what 1.1.4 returned for the same seed, algorithm and arguments, on every runtime.

- Never change an algorithm, the seed hash, or how many numbers a method draws.
- A fix that would change a sequence goes under a new name (a method or a `PRNG` member), with a decision entry and a changelog line.
- `test/golden/1.1.4.json` (322 cases), `test/golden/2.0.0.json` (150 cases) and `test/golden/2.0.0-npm.json` (507 cases, with edge inputs, every error and how many numbers each call draws) are the contract. The first and last were captured from the published packages, the second from the 2.0.0 build before its release. Never regenerate them, and never compare their numbers with a tolerance. CI fails when any of them, their capture scripts or `codec.cjs` differ from the commit that added them.

## Commands

```bash
npm ci
npm run build          # tsdown -> dist/ (index.mjs, index.cjs, index.d.mts, index.d.cts, maps)
npm test               # build, then node --test: golden, unit, generators, distribution, package shape
npm run test:dist      # the same suites against the dist/ already built
npm run test:consumers # pack, install the tarball in a scratch project, run the ESM, CJS and type fixtures
npm run coverage       # c8; fails under 95% lines or 90% branches
npm run lint           # xo
npm run typecheck      # tsc --noEmit
npm run check          # publint, attw --pack ., npm pack --dry-run
```

`npm test` on a clone of `master` passed 2255 of 2255 tests on 2026-09-29 (Windows 11, Node 24.18). `CONSUMER_RUNTIMES=bun,deno` adds Bun and Deno to the consumer tests. `CONSUMER_PACKAGE=seeded-random-utilities@<version>` installs from npm instead of the local tarball.

Building needs Node 22.18 or later (tsdown); the built package and the tests run on Node 20 and up.

## Layout

| Path | What it holds |
|---|---|
| `src/generators.ts` | The algorithms, the seed hash and `PRNG`, ported from rand-seed 0.1.5 with its MIT notice |
| `src/rand.ts` | `Rand`, and parsing of seeds and algorithm names |
| `src/seeded-random-utilities.ts` | The class; its 1.1.4 method bodies are carried over expression by expression |
| `src/random-utilities.ts` | The public types |
| `test/golden/` | The recorded 1.1.4 and 2.0.0 results and the scripts that captured them |
| `test/unit/generators.test.js` | Every algorithm checked against BigInt versions written from the authors' C code |
| `test/consumers/` | ESM, CommonJS and TypeScript projects that install the packed tarball |

## CI

`ci.yml` runs on every push to `master` and every pull request:

- lint, typecheck and the package checks;
- the tests on Node 20, 22, 24 and 26 on Ubuntu, and on Node 24 on Windows and macOS;
- the consumer tests under Bun and Deno.

It builds on Node 24 in every job, then switches to the job's Node line to run the tests. The ruleset on `master` requires the final `ci` job, which passes only when all the others do.

## Releasing

1. Update `CHANGELOG.md`; a release heading carries its date.
2. `npm version <major|minor|patch>`, then `git push --follow-tags`.
3. `release.yml` checks that the tagged commit is on `master` and waits (up to 30 minutes) for `ci` on it to pass. It then lints, checks the golden files, tests and packs once. It checks the tarball's files, size and version, and runs the consumer fixtures on that tarball (Linux with Node 24 and 20, Windows). It stages exactly that tarball through trusted publishing (with provenance) and creates the GitHub Release. AGENTS.md forbids publishing from a machine and creating or storing an npm token.
4. The maintainer approves the staged version on npmjs.com with two-factor authentication.
5. `verify-published.yml` installs the version from npm and checks it on Node 20 to 26 on three systems, Bun and Deno.

The trusted publisher on npm names `release.yml`, so renaming that file breaks publishing.

## This wiki

The wiki is a separate git repository, `https://github.com/m4bwav/seeded-random-utilities.wiki.git`. Every example on it was printed by a script run against the published package, kept in the repository as `ai-docs/notes/2026-09-29-wiki-verify.mjs` (for 2.0.1) with its output beside it. The note next to them, `ai-docs/notes/2026-09-28-github-wiki.md`, says how to update the wiki for a new release.
