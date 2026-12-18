# JOONS 3.0 · module contract

Use a separate branch and workspace per job. Own one module directory. Agree before editing shared manifests, release code or public contracts. Use temporary directories, unique database paths and ephemeral ports. Never copy private settings, tokens, host lists or real user content.

Use upstream tools for functionality. Rust handles transport, approvals and evidence. Use fixed executable paths and argv. Never evaluate strings from a model. Do not expose deploy or publish as a read-only tool. Keep stdout clean for MCP.

Start with template and a synthetic fixture. Include a short tool description, version, input schema, expected result, read-only smoke call and failure tests. Run cargo fmt --all --check and cargo test --workspace --locked. Include [skip ci] in commit messages. The maintainer runs joons-release ci on the final integrated commit for each target. Report SHA, target, receipt and observed calls. No production credentials, deployment or direct pushes by workers.
