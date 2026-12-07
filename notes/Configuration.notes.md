## Config file and precedence

The config is read from the YAML file named by `CONFIG_FILE` or `--config-file`; none is read unless
named. Every setting also has an env var and a flag, and a flag beats an env var, which beats the
file.

## Backends and agents

The table shows `backends` and `agents` as lists without their entries' fields. Those fields are in
`/config.schema.json` under `$defs` (`AgentEntry`, `OpenAIResponsesConfig`), which is also in the repo as
[`generated/config.schema.json`](https://github.com/kubed-io/hotline/blob/main/generated/config.schema.json),
and in
[`examples/config.yaml`](https://github.com/kubed-io/hotline/blob/main/examples/config.yaml).
