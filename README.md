# keypaste's building blocks

Small C# parts that [keypaste](https://github.com/notinferred/keypaste) uses and that know nothing about vaults, so they can be read and checked on their own.

| File | What it does |
|---|---|
| `AtomicFile.cs` | Replaces a file in one rename, so a reader finds the old contents or the new, never part of either |
| `Toml.cs`, `TomlWriter.cs` | A strict reader and writer for the part of TOML keypaste's settings use |
| `Csv.cs` | A strict CSV reader, for importing from other password managers |
| `Syntax.cs` | The `keypaste` command's verbs and options |
| `MessageFramer.cs` | Messages over a local connection, one per line, with a limit on their size |
| `SecretMemory.cs`, `MemoryDumps.cs` | Keep secrets out of swap and crash dumps, as far as each system allows |
| `SemanticVersion.cs` | Compares release versions |

## Use

This isn't a published package. keypaste includes it as a Git submodule in `src/Keypaste.Infrastructure`, where its tests and its CI are too. To build and test it, [build keypaste](https://github.com/notinferred/keypaste/blob/main/CONTRIBUTING.md).

Report a problem in [keypaste's issues](https://github.com/notinferred/keypaste/issues), and a security problem [privately](https://github.com/notinferred/keypaste/blob/main/SECURITY.md#reporting-a-vulnerability).

## Licence

[MIT](LICENSE)
