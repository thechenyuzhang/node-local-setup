# A directory scaffold for a Node.js API

This repository sketches where HTTP handlers, application decisions and database access could live as an API grows. The JavaScript files are empty placeholders. There is no server to start, listening port or implemented health endpoint.

## Trace a proposed health check

Follow a hypothetical `GET /health` request through the folders.

1. [The HTTP health folder](src/ports/api/health/) would accept a request and translate the result into an HTTP response.
2. [Application handlers](src/application/commandHandler/) would decide what a healthy response requires.
3. [Infrastructure](src/infrastructure/) could supply a database or external service check. Replacing it with an in-memory implementation should leave the HTTP response contract unchanged.

The [entry file](src/index.js) is available for wiring the pieces together. Empty directories use `.gitkeep` so that clone operations preserve this layout.

## Check the scaffold

With Node.js and npm installed, run `npm run check` from the repository root. This parses the entry file and ESLint configuration without installing packages. It does not exercise an API or run ESLint.

[EditorConfig](.editorconfig) specifies two-space indentation. The [Babel preset](.babelrc) and [lint configuration](.eslintrc.js) reference additional packages that the manifest does not install. Choose compatible tooling before enabling them on a real project.
