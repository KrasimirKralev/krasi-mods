# Contributing

Bug reports, ideas and focused pull requests are welcome.

## Develop

```sh
claude plugin validate plugins/model-guard   # manifest and hooks module
claude plugin validate .                     # the marketplace file
claude plugin test plugins/model-guard       # the tests
claude --plugin-dir plugins/model-guard      # a session with your working copy loaded
```

An interactive session started with `--plugin-dir` writes the API's type declarations into
`plugins/model-guard/.claude-plugin/types/` (gitignored). The plugin's `tsconfig.json` extends them,
so `tsc -p plugins/model-guard` then type-checks it.

## Rules for a change

- A change in behaviour comes with a test.
- With empty settings every spawn must run exactly as it would without the mod.
- No new capability (files, processes, network) without saying so in the README.
