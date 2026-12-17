# Where should a health check live?

**Node.js directory scaffold** · The folders separate HTTP, application policy and infrastructure. The JavaScript files are placeholders.

| Hypothetical failure | Liveness question | Readiness question |
| --- | --- | --- |
| Database disconnected | Can the process still answer? | Can it serve a database-backed request? |
| Database slow | Is the process responsive? | Did its dependency check time out? |

I would make the policy explicit before wiring the folders together. A process can still respond while a dependency is unavailable. A single unexplained “healthy” flag would hide this distinction. The proposed responses are design questions for a future implementation.

## Trace a proposed health check

Follow a hypothetical `GET /health` request through the folders.

1. [The HTTP health folder](src/ports/api/health/) would accept a request and translate the result into an HTTP response.
2. [Application handlers](src/application/commandHandler/) would decide what a healthy response requires.
3. [Infrastructure](src/infrastructure/) could supply a database or external service check. Replacing it with an in-memory implementation should leave the HTTP response contract unchanged.

The [entry file](src/index.js) is available for wiring the pieces together. Empty directories use `.gitkeep` so that clone operations preserve this layout.

<details>
<summary>Verify the empty scaffold and review tooling requirements</summary>

## Check the scaffold

With Node.js and npm installed, run `npm run check` from the repository root. This parses the entry file and ESLint configuration without installing packages. It does not exercise an API or run ESLint.

[EditorConfig](.editorconfig) specifies two-space indentation. The [Babel preset](.babelrc) and [lint configuration](.eslintrc.js) reference additional packages that the manifest does not install. Choose compatible tooling before enabling them on a real project.

</details>
