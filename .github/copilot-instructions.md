# Repository Instructions

## Project Context

- This is the legacy `@solana/spl-token-registry` repository. It is end-of-life; the README directs new metadata work to Metaplex rather than this legacy token list.
- Preserve existing behavior unless the task explicitly targets the legacy package or data-maintenance automation.
- Treat `src/tokens/solana.tokenlist.json` as published product data, not as an example fixture.
- Review changes at the narrowest relevant scope: package code, token-list data/schema, assets, or GitHub/Go automerge automation.

## Repository Map

- `src/index.ts` exports the public TypeScript API.
- `src/lib/tokenlist.ts` contains the resolver strategies, public types, and `TokenListContainer` filtering API.
- `src/lib/tokenlist.spec.ts` contains AVA unit tests.
- `src/tokens/solana.tokenlist.json` is the bundled legacy token list.
- `automerge/schema.cue` defines CUE validation and strict checks for newly proposed tokens.
- `automerge/` contains the Go PR automerge and PR JSON parser.
- `assets/mainnet/<mint-address>/` contains legacy token logos and related assets.
- `validate.sh` runs CUE validation for the token list.

## TypeScript Conventions

- Keep public exports through `src/index.ts`; add new implementation exports to `src/lib/tokenlist.ts` only when they are intentionally public.
- Preserve strict typing and readonly fields in public data interfaces.
- Keep resolver behavior compatible with `Strategy.GitHub`, `Strategy.Static`, `Strategy.Solana`, and `Strategy.CDN`.
- Network resolution must retain the static JSON fallback behavior in `queryJsonFiles`.
- Follow the existing ESLint import-order, Prettier, and strict TypeScript configuration. Do not introduce generated `dist` files or `src/**/*.js` files.
- Extend `src/lib/tokenlist.spec.ts` for behavior changes in filtering or resolution. Prefer `Strategy.Static` for deterministic tests.

## Token-List Data Rules

- When editing `src/tokens/solana.tokenlist.json`, validate against `automerge/schema.cue` and run duplicate-address checks.
- Preserve the existing JSON structure and formatting. Use chain IDs `101`, `102`, or `103`; addresses must be valid Solana Base58 addresses.
- Keep token names and symbols within the CUE schema, and reuse only existing tags unless the task also adds an appropriate tag definition.
- Update list version fields according to legacy semantics: increment `major` for removals or address changes, `minor` for additions, and `patch` for metadata changes.
- Updating a token's logo should place the asset under `assets/mainnet/<mint-address>/` and use the matching raw GitHub URL where repository conventions do so.
- Do not invent or weaken CUE whitelist exceptions, schema constraints, or duplicate-token checks.

## Go and Automerge Conventions

- Run `gofmt` on changed Go files.
- Keep parser decoding strict: unknown fields are currently rejected, and PR input remains normalized by `automerge/parser`.
- Add or update Go tests in `automerge/**/*_test.go` when changing parser or automerge behavior.
- Do not alter credentials, GitHub API privileges, or merge behavior unless the task explicitly requires it.

## Formatting and Validation

- Respect `.editorconfig`: LF, two-space TypeScript/Markdown indentation, four-space tab-indented Go, final newline, and 80-column Markdown is disabled.
- Use `yarn test` for the complete TypeScript build, lint, formatting, and AVA unit-test suite.
- Use `yarn fix` only when a task intentionally requires repository-wide Prettier/ESLint changes.
- Use `./validate.sh` for CUE token-list schema validation when CUE is available.
- Use `cd automerge && go test ./...` for the Go automerge packages.
- Run the smallest relevant validation first, then expand to `yarn test` and CUE/Go checks for cross-cutting changes.

## Change Discipline

- Make surgical changes and do not add package-release or version-bump commits unless requested.
- Never run destructive or release-only scripts such as `git clean`, `reset-hard`, `prepare-release`, or `doc:publish` for routine changes.
- Inspect the final diff for accidental changes to the large JSON list, binary assets, generated files, dependencies, or lockfiles.
