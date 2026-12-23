# mod-workflows

Shared GitHub Actions workflows for my Minecraft mods, so each mod repo needs only a
short file to release to GitHub and Modrinth.

## Mod release

`.github/workflows/modrinth-release.yml` is a reusable workflow. On a version tag it:

1. waits for the mod repo's Build workflow on that commit to pass,
2. takes the jars that run made, so what ships is what was tested,
3. creates a GitHub release with every jar and the matching `CHANGELOG.md` section,
4. uploads each jar to Modrinth as its own version (for example `1.0.0+26.4-fabric`),
   tagged with its loader and every released Minecraft version in its minor line
   (a 26.1.2 jar is listed for 26.1, 26.1.1 and 26.1.2).

Jars for Minecraft 1.x are tagged with their exact version instead (`3.0.0+1.21.1-fabric`
is listed for 1.21.1 only), because releases in a 1.x minor line, like 1.21.1 and 1.21.4,
can't run the same jar.

Versions already on Modrinth are skipped, so a failed run can be re-run. A tag like
`v1.1.0-beta.1` goes out as beta on Modrinth and as a pre-release on GitHub. On pull
requests, manual runs, and when no token is set, the Modrinth step is a dry run that
lists what it would upload in the run summary.

### Using it in a mod repo

The mod repo needs:

- `version=` in `gradle.properties`,
- a Build workflow (default `build.yml`) that runs on push and uploads the jars as
  artifacts whose names start with the mod id,
- jars named `<mod_id>-<loader>-<minecraft>-<version>.jar`,
- the `MODRINTH_TOKEN` secret (see below).

Then add `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    tags: ["v*"]
  pull_request:
    paths: [".github/workflows/release.yml"]
  workflow_dispatch:

jobs:
  release:
    uses: WBMJunior-Minecraft/mod-workflows/.github/workflows/modrinth-release.yml@main
    permissions:
      contents: write
      actions: read
    with:
      mod_id: serverutilitycommands
      mod_name: Server Utility Commands
      modrinth_project: server-utility-commands
      expected_jars: 8
      fabric_depends: fabric-api
      neoforge_depends: ""
    secrets: inherit
```

Optional inputs: `build_workflow` (default `build.yml`) and `release_footer` (a line added
under the changelog).

### Older Minecraft versions on a branch

A mod can keep an older Minecraft version going on a branch of its own, when that version
is too far from the main branch to build from the same code. Charm of Sealing builds 26.x on
`main` and 1.21.1 on the branch `1.21.1`. The branch keeps the same `version=` and its own
`release.yml` with its own `expected_jars`.

Release the branch with a tag that adds a label after a `+`:

```
gh api repos/WBMJunior-Minecraft/<repo>/git/refs -f ref=refs/tags/v3.0.0+1.21.1 -f sha=<branch commit>
```

The branch's jars join the GitHub release `v3.0.0` when it exists, so one release lists
every version, and go to Modrinth as their own versions.

### The Modrinth token

One Modrinth personal access token with the **Create versions**, **Read projects** and
**Read versions** scopes works for all projects. The two read scopes let a tag upload to a
project that is still a draft or in review, which Modrinth hides from requests without a
token. It is stored once as the organization secret `MODRINTH_TOKEN` on
WBMJunior-Minecraft (Settings > Secrets and variables > Actions), shared with all
repositories, and `secrets: inherit` passes it to this workflow. New mod repos need nothing
added. On GitHub's free plan only public repos can read organization secrets, so a private
mod repo needs its own copy:

```
gh secret set MODRINTH_TOKEN --repo WBMJunior-Minecraft/<repo>
```

A repo's own `MODRINTH_TOKEN` takes precedence over the organization's.

To pause uploads for one repo, add the Actions variable `MODRINTH_PUBLISH` with the value
`false` there.

### Releasing

```
git tag v1.0.0
git push origin v1.0.0
```

The tag must match `version=` in `gradle.properties`, or the run stops before anything
is released.

For a brand-new Modrinth project, the order is:

1. Create the project on Modrinth and leave it as a draft.
2. Make the mod repo public (or give it its own `MODRINTH_TOKEN`, see above).
3. Push the tag. The run uploads every jar to the draft project.
4. Submit the project for review on Modrinth. Modrinth only accepts a project with at least
   one version, so this comes after the tag.
5. The versions go public when Modrinth approves the project.

A jar uploaded by hand isn't uploaded again if its version number is the one this workflow
uses, such as `1.0.0+26.4-fabric`; the run skips it and uploads the rest.

## Access

Other repos can only call this workflow while this repo is public. It holds no secrets.

## License

LGPL-3.0-only. See [LICENSE.md](LICENSE.md) and [COPYING](COPYING). By Wesley and Claude.
