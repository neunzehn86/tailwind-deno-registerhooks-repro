# Tailwind Deno Register Hooks Repro

Minimal reproduction for a Deno-specific Vite build failure with `@tailwindcss/vite@4.3.1`.

## Environment Used

```sh
deno --version
node --version
```

Observed locally:

```text
deno 2.8.2
node v22.14.0
```

## Reproduce The Deno Failure

```sh
deno task build
```

Expected result with `@tailwindcss/vite@4.3.1`:

```text
[vite:build-html] failed to resolve "extends":"@vue/tsconfig/tsconfig.dom.json" in .../tsconfig.app.json
```

The important shape of the project is:

- dependencies are declared through `deno.json`
- `nodeModulesDir` is `auto`
- Vite root is `_dev`
- root `tsconfig.json` references `tsconfig.app.json`
- `tsconfig.app.json` extends `@vue/tsconfig/tsconfig.dom.json`

## Node Comparison

After the Deno command has generated `node_modules`, run Vite through Node:

```sh
./node_modules/.bin/vite build
```

Expected result: Node builds successfully with the same generated `node_modules`.

## Regression Boundary

Changing these imports to `4.3.0` makes the Deno build pass:

```json
"@tailwindcss/vite": "npm:@tailwindcss/vite@4.3.0",
"tailwindcss": "npm:tailwindcss@4.3.0"
```

The failure appears to be introduced in `4.3.1` and tied to the `node:module.registerHooks` path added in `@tailwindcss/node@4.3.1`. Deno exposes `node:module.registerHooks`, while Node `v22.14.0` does not in this local test, so Tailwind takes a different hook path under Deno.
