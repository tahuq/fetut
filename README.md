# fejim

fejim handles zone diff for DNS records with no configuration and no third-party packages.

fejim - zone diff for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fetut/releases) and [wiki](https://github.com/tahuq/fetut/wiki)

## Motivation

The short version: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx fejim sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:tahuq/fetut
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
fejim [note] record #1: TTLs are cached by resolvers, so lowering one takes effect o
fejim [pass] record #2: trailing dots make a name absolute; without one it may be co
fejim [repair] record #3: a CNAME cannot coexist with other records at the same name
fejim [repair] record #4: TXT records longer than 255 bytes are split into several str
fejim [note] record #5: wildcard records do not match names that exist with other ty
fejim [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
fejim [repair] record #7: TTLs are cached by resolvers, so lowering one takes effect o
fejim [repair] record #8: trailing dots make a name absolute; without one it may be co
fejim [repair] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

fejim only handles zone diff for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
