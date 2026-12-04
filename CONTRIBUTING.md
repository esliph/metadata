# Contributing

## Code of conduct

Everyone who takes part in this project follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## Report a bug or request a feature

Open an issue at <https://github.com/Esliph/metadata/issues/new/choose> and pick a form.

Read [Known limitations](docs/reference/known-limitations.md) first: the behavior may already be documented.

Report a security vulnerability as described in [SECURITY.md](SECURITY.md). Do not open an issue for it.

## Set up

1. Install Node.js 22 or later.
2. Fork the repository and clone your fork.
3. Install the dependencies:

```bash
npm ci
```

[Architecture overview](docs/explanation/architecture/overview.md) describes the source layout and the test suites.

## Run the checks

Run each command on its own line, in this order:

```bash
npm run lint
npx tsc -p tests/tsconfig.json --noEmit
npx vitest run
npm run build
npm run check:package
```

CI runs the same checks on Node 22 and 24 for every pull request and push to `master`.

- Vitest does not check types, so the `tsc` line is required.
- `npx vitest run` writes the coverage report to `reports/tests/coverage`.
- `npm run check:package` needs the output of `npm run build`. It checks the manifest and the packed files, then installs the package in a temporary project that compiles and requires it.

To run one file or one test without coverage:

```bash
npx vitest run tests/public/decorator.spec.ts -t "class decorator" --coverage.enabled=false
```

`npm test` runs Vitest in watch mode.

## Keep parity with `reflect-metadata`

The library behaves like `reflect-metadata` 0.2.2 on every shared operation. The tests in `tests/parity` run each scenario on both libraries and compare the results.

The `reflect-metadata` store is process-global. In a parity test, create the metadata keys once per test, outside the scenario, and create the targets inside it.

## Update the documentation

The documentation is in English and follows [Diátaxis](docs/README.md).

- A change of behavior updates the matching pages in `docs/reference`, and the README when the behavior appears there.
- A new limitation goes to [Known limitations](docs/reference/known-limitations.md).
- A new task that users perform gets a page in `docs/how-to`.

## Write commit messages

Use the format `type: Description`, in English, with the verb in the gerund.

Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `config`.

Examples:

- `feat: Matching reflect-metadata 0.2.2 semantics`
- `test: Adding parity cases for the metadata decorator`

## Open a pull request

1. Branch from `master`.
2. Keep one topic in each pull request.
3. Link the issue the pull request closes.
4. Fill in the pull request template.

## Release

For maintainers.

1. Update `version` in `package.json` and commit.
2. Run the checks above.
3. Publish a GitHub release whose tag is the version, for example `3.0.0`.

Publishing the release starts `.github/workflows/publish.yml`. On Node 24 it runs `npm ci`, the checks and `npm publish`, with the `NPM_TOKEN` secret.

## License

Your contributions are published under the [MIT license](LICENSE).
