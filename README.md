# JOONS 3.0 · Legacy DevKit

This repository preserves the original combined Developer and Release distribution under MIT. Development continues in two canonical repositories.

| Maintained source | Entry point | Purpose |
| --- | --- | --- |
| [JOONS Developer](https://github.com/dbdefault/joons-developer) | joons-developer serve | Module templates and MCP contract checks |
| [JOONS Release](https://github.com/dbdefault/joons-release) | joons-release serve | Local CI, package receipts and activation |

Contribute fixes in the individual repositories. Use their English setup instructions for new installations. Register each tool once per client. A future combined JOONS distribution will follow the independent modules. [JOONS Check](https://github.com/dbdefault/joons-check) starts with a specification only.

## Existing combined installations

Prefer [261218-a7b996](https://github.com/dbdefault/joons-devkit/releases/tag/261218-a7b996) for legacy installations. The original 261218 tag remains available for reproducibility and has a Windows file locking issue. Check the downloaded archive against a trusted SHA-256 before running any program. A receipt digest checks integrity but does not authenticate the publisher. Use an operator-owned installation directory.

    ./joons-release verify . --receipt <receipt-sha256>
    ./joons-release apply . /absolute/kit-root --confirm <receipt-sha256>
    ./joons-release start /absolute/kit-root

On Windows append .exe. Keep the launcher in its fixed location. Add the returned mcpServers.joons3 entry to the client. Reconnect to pick up a new current.json. The combined package also supports direct stdio with joons-release serve. Read developer.info and release.info, run developer.check for the bundled example and release.verify for the installed receipt. Activation and publishing stay on the operator CLI.

## Reproduce the legacy example

    cargo build --release --workspace --locked
    ./target/release/joons-developer check

Optional just tasks include build, doctor, check, book, inspect and package. The inspect task requires the official MCP Inspector CLI. Package uses system tar locally. With cargo-generate installed, run these commands in the repository root with a writable parent and an unused project name.

    just new hello-module
    cargo build --release --manifest-path ../hello-module/Cargo.toml
    ./target/release/joons-developer check --server ../hello-module/target/release/hello-module --contract ../hello-module/contract.json

Only probe trusted executables. They run with your OS privileges. A read-only hint is declarative. The legacy probe expects a no-argument stdio server, a single contract and exact input schema and structured result equality. Check process startup, initialization, tool registration and the declared schema before troubleshooting results. The default timeout is 15 seconds. Changing timestamps and metrics need separate schema tests.
