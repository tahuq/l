# teriv

teriv validates HTML pages for canonical watch and reports problems in a stable, sortable format.

Canonical watch checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/l/releases) and [wiki](https://github.com/tahuq/l/wiki)

## Quick start

```sh
npx teriv sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: heading levels are often skipped, which hurts navigation for screen readers. Example two: inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:tahuq/l
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- A canonical link only helps when it points to a reachable page.
- Browsers repair broken markup differently than strict parsers.
- Relative links resolve against the base element when one is present.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken pages; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers. Relative links resolve against the base element when one is present.

## Example run

```
[FIXABLE] teriv page=1 heading levels are often skipped, which hurts navigation for
[OK] teriv page=2 inline event handlers block a strict content security policy
[OK] teriv page=3 the lang attribute affects hyphenation and screen reader voi
[OK] teriv page=4 a canonical link only helps when it points to a reachable pa
[WARN] teriv page=5 browsers repair broken markup differently than strict parser
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

teriv only handles canonical watch for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
