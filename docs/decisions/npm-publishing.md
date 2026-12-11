# NPM Publishing Decision

## Decision

CodeMesh is never published to npm. Source-run only, on every version line. `private: true` stays in `package.json`.

Settled 2026-11-07. This supersedes the earlier "revisit for v1.0" wording below.

## Rationale

- Source-run installation keeps the release reversible and carries no upgrade or deprecation obligations.
- npm publishing would create support expectations around package naming, global installs, upgrades, and backwards compatibility.
- The name `codemesh` is already taken on npm by an unrelated project (`kiliman`, latest `0.2.5`, first published 2025-09-30), so publishing would need a different or scoped name anyway.
- `pnpm pack --dry-run` is already clean, so nothing is blocked by metadata — this is a choice, not a limitation.

## Not Revisited

The earlier version of this decision listed test coverage, fresh-clone verification and release automation as conditions for publishing at v1.0. Those are still worth doing for their own sake, but they are no longer gates on an npm release, because there will not be one.

## Current Install Path

Use source-run installation:

```sh
git clone https://github.com/SUDARSHANCHAUDHARI/CodeMesh.git
cd CodeMesh
pnpm install
pnpm build
node dist/cli/index.js --help
```
