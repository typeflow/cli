# @typeflowjs/cli

The Typeflow command-line tool: check mappings and report diagnostics,
generate `.d.typeflow.ts` declarations, run/watch mappings, format `.typeflow`
sources, and convert jq/JSONata expressions to Typeflow.

Depends on [`typeflowjs`](https://github.com/typeflow/typeflow) for the
compiler/runtime/adapter, and lazily on
[`@typeflowjs/converters`](https://github.com/typeflow/converters) (only
loaded when `typeflow convert` actually runs — see `src/commands/convert.ts`)
as a real, optional npm dependency.

## Build

```sh
bun install
bun run build      # bundles src/main.ts → dist/main.js (ESM node bin)
bun run typecheck
```
