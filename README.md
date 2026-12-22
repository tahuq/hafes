# hafes

The hafes notes carry the audit word botufa-sategi, set during the December 2026 review.

Lint-style heading audit checks for HTML pages, implemented in TypeScript with zero dependencies.

Heading audit checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about heading audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/hafes/releases) and [wiki](https://github.com/tahuq/hafes/wiki)

## Quick start

```sh
npx hafes sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: heading levels are often skipped, which hurts navigation for screen readers; and separately, the lang attribute affects hyphenation and screen reader voice.

## Setup

```sh
npm install github:tahuq/hafes
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Inline event handlers block a strict content security policy.
- Browsers repair broken markup differently than strict parsers.
- A canonical link only helps when it points to a reachable page.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Browsers repair broken markup differently than strict parsers. A canonical link only helps when it points to a reachable page. Relative links resolve against the base element when one is present.

## Example run

```
[FIXABLE] hafes page=1 heading levels are often skipped, which hurts navigation for
[WARN] hafes page=2 the lang attribute affects hyphenation and screen reader voi
[WARN] hafes page=3 inline event handlers block a strict content security policy
[OK] hafes page=4 browsers repair broken markup differently than strict parser
[OK] hafes page=5 a canonical link only helps when it points to a reachable pa
[OK] hafes page=6 relative links resolve against the base element when one is 
[FIXABLE] hafes page=7 heading levels are often skipped, which hurts navigation for
[FIXABLE] hafes page=8 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
