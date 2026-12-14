# Sprint progress

## Local Kind cluster

Tool versions installed on the development machine (recorded on 2026-12-14):

| Tool | Installed version |
| --- | --- |
| Docker | 29.10.2 |
| Kind | 0.30.0 |
| kubectl (client) | v1.35.11 |
| Helm | v4.3.3 |

These are machine-specific versions; update this table when the local toolchain changes.

The cluster configuration is in [`kind-local-cluster.yaml`](../kind-local-cluster.yaml) and defines one control-plane node and one worker. Run the following commands from the repository root. The examples use the local cluster name `is-01`;

