# buvox

Use buvox when you want sniff score on media types to fail loudly in CI instead of quietly in production.

Sniff score checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/fetut/releases) and [wiki](https://github.com/tahuq/fetut/wiki)

## Quick start

```sh
npx buvox sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Type and subtype are case-insensitive, parameter values may not be. That alone justifies a check. Add the fact that parameters like charset are part of the media type and change its meaning.

## Setup

```sh
npm install github:tahuq/fetut
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- File extensions map to types differently across operating systems.
- Multipart boundaries must not appear inside any part body.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[WARN] buvox type=1 type and subtype are case-insensitive, parameter values may 
[WARN] buvox type=2 parameters like charset are part of the media type and chang
[OK] buvox type=3 application/octet-stream is the safe default for unknown bin
[OK] buvox type=4 file extensions map to types differently across operating sy
[OK] buvox type=5 multipart boundaries must not appear inside any part body
[WARN] buvox type=6 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

buvox only handles sniff score for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
