# coder

A monorepo for separately installable Pi packages.

## What is included

This scaffold demonstrates how to keep one repository while publishing many installable Pi packages:

- individual skill packages
- individual extension packages
- bundle/meta packages
- room for prompts and themes later

## Workspace layout

```text
packages/
  skills/
    git-helper/
    release-manager/
  extensions/
    hello-tool/
  bundles/
    devtools/
    all/
```

## Install dependencies

```bash
pnpm install
```

## Publish strategy

Each package under `packages/*/*` is an independent npm package tagged as a Pi package.

Examples:

```bash
pi install npm:@errfld/pi-skill-git-helper
pi install npm:@errfld/pi-ext-hello-tool
pi install npm:@errfld/pi-bundle-devtools
```

## Add more packages

Create new workspace packages under one of these folders:

- `packages/skills/<name>`
- `packages/extensions/<name>`
- `packages/prompts/<name>`
- `packages/themes/<name>`
- `packages/bundles/<name>`

Each package should include a `package.json` with a `pi` manifest, or use Pi's conventional directories.

## Versioning

This repo includes Changesets for multi-package releases:

```bash
pnpm changeset
pnpm version:packages
```

## Notes

- Pi can load skills from `skills/`, extensions from `extensions/`, prompts from `prompts/`, and themes from `themes/`.
- Bundle packages can reference resources from bundled dependencies in `node_modules/`.
- Keep package names stable once published.
