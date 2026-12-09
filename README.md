# OpenVEX GitHub actions

Actions and reusable workflows of the OpenVEX project.

## Reusable workflows

### vexflow triage

[`.github/workflows/triage.yaml`](.github/workflows/triage.yaml) runs the
[vexflow](https://github.com/openvex/vexflow) triage process for a triage
repository. It installs a pinned vexflow release, verifies it against its SLSA
provenance and updates the triage issues of the repositories it is given.

Call it from a workflow in the triage repository:

```yaml
on:
  schedule:
    - cron: '17 6 * * *'
  issue_comment:
    types: [created]
  workflow_dispatch:

permissions: {}

jobs:
  vexflow:
    permissions:
      contents: read
      issues: write
      id-token: write
      attestations: write
    uses: openvex/actions/.github/workflows/triage.yaml@<commit> # vX.Y.Z
    with:
      repositories: '["myorg/project", "myorg/other"]'
```

| Input | Default | Description |
| --- | --- | --- |
| `repositories` | required | JSON list of the repositories to monitor, as `org/name` slugs |
| `branch` | `main` | Branch of the repositories to scan |

The VEX statements are signed inside this workflow, so their sigstore
certificate names `openvex/actions/.github/workflows/triage.yaml` as the
signer, whatever the triage repository is. The ref the workflow is called at
is part of that identity: call it at the commit of a release or at its tag,
never at a branch.

The workflow only runs a released vexflow binary. It never checks out or runs
anything from the repository calling it.
