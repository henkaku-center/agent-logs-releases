# agent-logs-releases

Public release mirror for `henkaku-center/agent-logs`.

This repository only holds platform binaries for the `agent-logs` CLI as GitHub Release assets. The source code lives in the private `henkaku-center/agent-logs` repository; its release workflow cross-publishes built binaries here so the documented install URL keeps working without exposing the source:

```bash
curl -fsSL https://agent-logs.chibatech.dev/install.sh | bash
```

Direct downloads, checksums, and changelogs for each tagged version are under [Releases](https://github.com/henkaku-center/agent-logs-releases/releases).
