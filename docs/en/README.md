<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# notify

**Watch files and directories for changes**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Reports the files that were created, modified or removed since the last check. It compares snapshots of the directory tree, so it behaves the same on every system.

## Features

- Watches one file, one directory or a whole tree
- Check on demand, or wait for changes with a time limit
- Each change gives its kind, path and entry type

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add notify
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `notify.watch` | `مراقبة_الملفات.مراقبة` | The watcher |

## Notes

- A change that is undone between two checks is not seen.
- Each check reads the whole watched tree, so choose a longer interval for large trees.

## Dependencies

Installed automatically: [fnv](https://github.com/supax0/fnv), [walkdir](https://github.com/supax0/walkdir)

## License

[MIT](../../LICENSE)
