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
| `version` | `v0.0.7` | vexflow version to install. Releases before v0.0.5 do not verify, the assemble workflow needs v0.0.7 or later |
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

### vexflow assemble

[`.github/workflows/assemble.yaml`](.github/workflows/assemble.yaml) assembles
the VEX data of a commit and signs it. Run it when releasing a project whose
vulnerabilities are triaged in a vexflow triage repository: it gathers the VEX
statements that apply to the commit and writes them as an OpenVEX document in
a signed in-toto attestation.

Call it from the release workflow of the project, after the jobs that build
the release and generate its SLSA provenance:

```yaml
jobs:
  vex:
    needs: [release, provenance]
    permissions:
      contents: read
      id-token: write
    uses: openvex/actions/.github/workflows/assemble.yaml@<commit> # vX.Y.Z
    with:
      triage-repository: myorg/.vexflow
      manifest-artifact: slsa-attestations
      manifest-signers: |
        sigstore(regexp)::https://token\.actions\.githubusercontent\.com::^https://github\.com/slsa-framework/actions/\.github/workflows/attest_actions\.yml@.*$
```

| Input | Default | Description |
| --- | --- | --- |
| `triage-repository` | `.vexflow` of the owner | Triage repository of the project, as an `org/name` slug |
| `branch` | `main` | Branch the commit is in, the one triaged in the triage repository |
| `commit` | commit of the run | Full hash of the commit to assemble the VEX data for |
| `manifest-artifact` | none | Artifact of the run with the manifests: files of SLSA provenance attestations |
| `manifest-signers` | none | Identities trusted to sign the manifests, one identity spec per line |
| `artifact-name` | `openvex-attestation` | Name of the artifact to upload the signed attestation as |

The result is a sigstore bundle, `openvex.sigstore.json`, uploaded as an
artifact of the run. The `artifact-name` output of the workflow names it. The
workflow does not publish the attestation anywhere else.

**Subjects.** The attestation is about the commit and about every artifact
the manifests say were built from it. Manifests are the provenance
attestations of the build: pass the artifact of the run that holds them in
`manifest-artifact`. Without it the attestation is only about the commit.

**Manifest signers.** Whoever writes a manifest decides which artifacts get
into a signed attestation, so the workflow never reads unverified manifests:
`manifest-signers` is required with `manifest-artifact`, and a manifest that
none of them signed fails the run.

**Signer.** The attestation is signed inside this workflow: its sigstore
certificate names `openvex/actions/.github/workflows/assemble.yaml` as the
signer and the calling repository as its source. The ref the workflow is
called at is part of that identity: call it at the commit of a release or at
its tag, never at a branch.

The workflow only runs a released vexflow binary. It clones the calling
repository to scan it and never runs anything from it.

## Internal references

The workflows and actions here refer to each other with GitHub's `$/`
same-repository syntax, so they always run together at the commit the caller
pinned. It needs an Actions runner on version 2.336.0 or newer and is not
available in GitHub Enterprise Server.
