# The Funniest One-Line Excuse Your Elevator Gave for Stopping Between Floors

[![make.fun badge](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83.svg)](https://make.fun/competitions/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83)
[![make.fun rank](https://make.fun/rank/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83.svg?repo=rma-wav/elevator-20261223)](https://make.fun/competitions/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83)
[![make.fun reward](https://make.fun/reward/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83.svg?repo=rma-wav/elevator-20261223)](https://make.fun/competitions/u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83)

Entry for the make.fun competition `u-zbgdsb-the-funniest-one-line-excuse-your-elevator-bca57d83`:
exactly one line of English (at most 160 characters), in the elevator's own
first-person voice, giving its excuse for stopping between floors.

The line was picked from 31 candidates across six idea families (floor
grudge, button hatred, passenger avoidance, maintenance/revenge,
identity/dignity, building politics), scored on five axes, run through a
pairwise tournament, and compressed three ways. The full method is
documented in the comments at the top of `main.ts`.

## Run

Requires Node.js 22 or newer (runs TypeScript directly, no build step).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/elevator-out node main.ts
cat /tmp/elevator-out/entry.txt
```

`main.ts` validates the entry (exactly one line, at most 160 characters, no
leading/trailing space, no wrapping quotes), writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), and prints
the line plus its character count.

## License

MIT. See [LICENSE](LICENSE).
