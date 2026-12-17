# Melos Action

Activates [Melos](https://github.com/invertase/melos) for your GitHub workflow.
It can also automatically version, dry-run and publish your packages to pub.dev.

> [!NOTE]
> Remember to check the "Allow GitHub Actions to create and approve pull
> requests" checkbox in the bottom of the Actions > General section of your
> repository settings if you want to use `create-pr: true`.

## Installation

The `melos-action` needs to have either dart or flutter on the path before it
can activate melos. With this set up it will automatically add melos to your
path and run `melos bootstrap`, for more advanced usa-cases, like automatic
releases, see the [Parameters](#parameters) section.

### With Flutter

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: subosito/flutter-action@v2
  - uses: bluefireteam/melos-action@v3
```

### With Dart

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: dart-lang/setup-dart@v1
  - uses: bluefireteam/melos-action@v3
```

## Parameters

There are a few parameters that can be set to customize the behavior of the
action, they are all optional.

| Parameter                 | Default                                         | Description                                                                                                  |
| ------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| melos-version             | latest                                          | The version of Melos to activate.                                                                            |
| run-bootstrap             | true                                            | Whether to run `melos bootstrap` after activating Melos.                                                     |
| enforce-lockfile          | false                                           | Whether the versions in the lockfiles should be enforced.                                                    |
| run-versioning            | false                                           | Whether packages should be versioned.                                                                        |
| run-versioning-prerelease | false                                           | Whether packages should be versioned as a prerelease.                                                        |
| run-versioning-graduate   | false                                           | Whether packages should be versioned while graduating prereleases to stable.                                 |
| include-private           | false                                           | Whether to include or exclude packages with `publish_to: "none"`                                             |
| publish-dry-run           | false                                           | Whether packages should be dry-run published.                                                                |
| publish                   | false                                           | Whether packages should be published to pub.dev.                                                             |
| create-release            | false                                           | Whether a GitHub release (with notes from the package's CHANGELOG.md) should be created for the tagged package, or for the whole workspace when using a [workspace tag](#tag-formats). |
| release-prerelease        | auto                                            | Whether the GitHub release is marked as a prerelease. `auto` detects it from the version (any `-` suffix).    |
| dart-version              | stable                                          | The Dart version that should be used for OIDC setup for publishing. Pass in `'none'` to setup this manually. |
| create-pr                 | false                                           | Whether to create a PR with the changes made by Melos.                                                       |
| pr-title                  | chore(release): Publish packages                | The title to use for the PR created when `create-pr` is true.                                                |
| pr-body                   | A table of the updated packages                 | The body to use for the PR created when `create-pr` is true. By default it lists the previous and new version of each updated package. |
| close-existing-pr         | true                                            | Whether open release PRs from previous runs should be closed (and their branches deleted) when a new PR is created. |
| token                     | GITHUB_TOKEN                                    | Token used when creating the PR. Use a PAT or GitHub App token to trigger workflows on the created PR.       |
| tag                       | false                                           | Whether tags for the packages should be created and pushed, see [Tag formats](#tag-formats).                 |
| git-email                 | contact@blue-fire.xyz                           | The email to use when committing changes.                                                                    |
| git-name                  | Melos Action                                    | The name to use when committing changes.                                                                     |

To set a specific parameter you use the `with` keyword in your action, like in
the example below.

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: subosito/flutter-action@v2
  - uses: bluefireteam/melos-action@v3
    with:
      run-bootstrap: false
```

### Set melos version

You can set a version constraint for the melos version if you don't want the
latest version (default).

Simply adding the version, like in the example below, will guarantee that
exactly the specified version is activated.

You can also use all range constraints that exist for pub.
For example `'^1.0.0'` would allow any version from 1.0.0 to 2.0.0 (but not
including 2.0.0). If you want an even tighter restriction you can define the
version like this `'>=1.2.0 < 1.3.0'` which would allow any version between
1.2.0 (included) to 1.3.0 (excluded).

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: subosito/flutter-action@v2
  - uses: bluefireteam/melos-action@v3
    with:
      melos-version: "1.2.0"
```

### Automatic versioning and publishing

It is recommended that you read through and follow the set-up steps at
[dart.dev](https://dart.dev/tools/pub/automated-publishing) before continuing,
not applicable for dry-runs of course. Ensure that **publishing from `workflow_dispatch` events** is enabled:

<img src="docs/images/publish-pub-dev-settings.png" alt="Pub.dev settings for publishing from workflow_dispatch" width="80%">

Remember that if your package isn't already published to pub.dev you need to
manually publish it the first time, after that you can use the action to
automatically publish it.

If you want to semi-automatically release your packages for example when a new PR is
merged you have a few different options:

<img src="docs/images/publish-workflow-dispatch-tag.png" style="bottom:0;" width="30%" align="right">

1. **[Version and release on workflow dispatch:](./examples/01-workflow-dispatch)**
   Create three actions: one which versions and dry-run publishes your packages
   and then creates a release preparation PR when this workflow is triggered.
   And a second action that creates a tag when the PR is merged and starts the
   release workflow.
   In the third action a dispatch workflow is created to publish the created
   tags to pub.dev.
2. **[Version and release on each PR:](./examples/02-release-on-pr)**
   Create three actions: one which versions and dry-run publishes your packages
   and then creates a release preparation PR every time a PR from a contributor
   is merged. The other two are the same as in 1).
3. **[Only run dry-run versioning and publishing as a check:](./examples/03-check-only)**
   Only use the action to ensure in your pipeline that your packages are
   releasable, i.e. doesn't fail any dry run.

**Note:** Publishing directly from GitHub Actions to pub.dev only works if dispatched from a _tag_, not from a branch.

And this note is worth repeating - Remember to check the "Allow GitHub Actions
to create and approve pull requests" checkbox in the bottom of the
Actions > General section of your repository settings if you want to use
`create-pr: true`.

#### Using a custom token for PR creation

By default, PRs created by the action use the `GITHUB_TOKEN`, which does not
trigger downstream workflows (e.g. CI checks) on the created PR. To work around
this, pass a PAT or GitHub App token via the `token` input:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: subosito/flutter-action@v2
  - uses: bluefireteam/melos-action@v3
    with:
      run-versioning: true
      create-pr: true
      token: ${{ secrets.MY_GITHUB_PAT }}
```

See the [examples directory](./examples) to get files that you can copy and
paste into your repository.

### Tag formats

By default each package is tagged as `my_package-vX.Y.Z`, and the publish
workflow that is started for such a tag publishes only that package.

Melos 8.6.0 and later also uses plain version tags on the `vX.Y.Z` format in
two cases, both of which the action detects automatically:

- The root package of a workspace with
  [`useRootAsPackage`](https://melos.invertase.dev/configuration/overview#userootaspackage)
  enabled is tagged as `vX.Y.Z`, while all other packages are still tagged as
  `my_package-vX.Y.Z`. A `vX.Y.Z` tag publishes and releases the root package.
- A workspace versioned in lockstep (`command/version/mode: fixed`) with
  [`command/version/workspaceTag`](https://melos.invertase.dev/configuration/overview#workspacetag)
  enabled is tagged with a single `vX.Y.Z` tag for the whole workspace. A
  `vX.Y.Z` tag publishes all packages in the workspace and creates one GitHub
  release with the release notes of all packages combined.

The action tells these two cases apart by reading `workspaceTag: true` from
the `melos` section of the root `pubspec.yaml`.

## Outputs

| Output | Description                                                                                 |
| ------ | ------------------------------------------------------------------------------------------- |
| tags   | The space separated tags that were created and pushed to the repository when `tag` is true. |

The `tags` output makes it easy to start the publish workflow for each created
tag, regardless of the [tag format](#tag-formats):

```yaml
steps:
  - uses: actions/checkout@v4
    with:
      fetch-depth: 0
  - uses: subosito/flutter-action@v2
  - uses: bluefireteam/melos-action@v3
    id: melos
    with:
      tag: true
  - run: |
      for tag in ${{ steps.melos.outputs.tags }}; do
        gh workflow run release-publish.yml --ref "$tag"
      done
    env:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```
