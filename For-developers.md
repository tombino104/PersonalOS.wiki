# For developers

The wiki is for people who use the app. The technical documentation lives in the repository, next to the code, so it stays in step with it:

- [Running it](https://github.com/tombino104/PersonalOS/blob/main/docs/running.md): settings, environment variables, command line, backups.
- [Running on umbrelOS](https://github.com/tombino104/PersonalOS/blob/main/docs/umbrel.md): how the community app store works.
- [Writing a plugin](https://github.com/tombino104/PersonalOS/blob/main/docs/plugins.md): the plugin manifest, permissions, events and receiving data from outside.
- [Health plugin](https://github.com/tombino104/PersonalOS/blob/main/docs/health.md): the address and the formats it accepts.
- [Contributing](https://github.com/tombino104/PersonalOS/blob/main/CONTRIBUTING.md) and [Security](https://github.com/tombino104/PersonalOS/blob/main/SECURITY.md).
- [Changelog](https://github.com/tombino104/PersonalOS/blob/main/CHANGELOG.md).

## In short

- Backend: Python 3.13 with FastAPI and SQLite. Interface: Svelte 5 with Vite.
- The core is small. Everything else is a plugin with a manifest and its own tables.
- The scoring engine is one isolated function, covered by tests.
- Tests: `python -m pytest` for the backend, `npm test` in `web/` for the interface.
