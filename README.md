# OpenVEX GitHub actions

Actions and reusable workflows of the OpenVEX project.

## Actions

### install/vexflow

Installs [vexflow](https://github.com/openvex/vexflow) in the runner. The
binary is downloaded from the release and verified against the SLSA provenance
published with it before it is put in the path, using the
[download-and-verify](https://github.com/policylabs/actions) action and the
SLSA Build Level 3 policy set.

```yaml
      - uses: openvex/actions/install/vexflow@<commit> # vX.Y.Z
```

| Input | Default | Description |
| --- | --- | --- |
| `version` | `v0.0.5` | vexflow version to install. Releases before v0.0.5 do not verify |
| `install-dir` | `$HOME/.openvex` | Path to install the binary |

## Reusable workflows

### vexflow triage

[`.github/workflows/triage.yaml`](.github/workflows/triage.yaml) runs the
[vexflow](https://github.com/openvex/vexflow) triage process for a triage
repository. It installs vexflow with the `install/vexflow` action of the same
commit and updates the triage issues of the repositories it is given.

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

## Internal references

The workflows and actions here refer to each other with GitHub's `$/`
same-repository syntax, so they always run together at the commit the caller
pinned. It needs an Actions runner on version 2.336.0 or newer and is not
available in GitHub Enterprise Server.
