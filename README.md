# Region Stockholm FHIR IG Template

This GitHub template provides a starting point for Region Stockholm FHIR Implementation Guides. It includes a sample FSH profile and instance, Swedish authoring pages, a Region Stockholm graphic profile, and GitHub Actions for validation, QA, branch builds, and release preparation.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/regionstockholm/fhir-ig-template)

## Repositories and responsibilities

| Repository | Responsibility |
|---|---|
| `regionstockholm/fhir-ig-template` | Starting point for new IG repositories. |
| `regionstockholm/fhir-graphic-profile` | Shared Region Stockholm styling for IG Publisher. |
| `regionstockholm/fhir-ig-workflows` | Reusable workflows and setup actions called by an IG repository. |
| `regionstockholm/pub` | Intended web root for published IG files. Release preparation does not access or modify this repository. |

Creating a repository from this template copies its files once. Later template changes are not automatically copied into existing IG repositories. Reusable workflow fixes can reach repositories that call the corresponding shared workflow version.

## Create and configure an IG

1. Select **Use this template** and create a repository under `regionstockholm`.
2. Replace the sample identity and content in `sushi-config.yaml`, `ig.ini`, `publication-request.json`, `input/fsh/`, and `input/pagecontent/`.
3. Keep the `id` in `sushi-config.yaml` consistent with the generated ImplementationGuide filename in `ig.ini`.
4. Choose a stable canonical URL. The intended Region Stockholm publication path is `https://pub.regionstockholm.se/fhir/implementationguide/<name>`, where `<name>` is the final path segment and matches the IG folder in `pub`.
5. Update the package link in `input/pagecontent/downloads.md` and the matching expected warning in `input/ignoreWarnings.txt`.
6. Confirm the GitHub Actions workflow permissions allow repository contents to be written. Branch builds deploy to the IG repository's `gh-pages` branch.
7. Enable GitHub Pages from `gh-pages` at the repository root after the first successful branch build.
8. Create a `develop` branch from `main` if using the recommended feature-branch workflow.
9. Update the Codespaces badge link in this README to point to the new repository.

The template's current example identity (`regionstockholm.example.template`) and canonical URL are placeholders for the template itself. Give each new IG its own package id, canonical URL, display name, repository links, and content before publishing.

The graphic profile reference in `ig.ini` currently points to the `main` branch of `fhir-graphic-profile`. Use a release tag once that repository provides a versioned release. Reusable workflow calls are pinned to an immutable, tested commit so a fix can be exercised without moving a release tag.

## Work from GitHub without installing SUSHI

You can author in the GitHub web editor or Codespaces and let GitHub Actions build and validate the IG. Push a branch to run SUSHI validation and the branch build; open a pull request to run the full IG Publisher QA with FHIR R4 terminology validation. No local SUSHI, Java, or Ruby installation is required for this workflow. The local development instructions below are optional.

## Workflows

The files in `.github/workflows/` define triggers and permissions. Release preparation is implemented centrally in `regionstockholm/fhir-ig-workflows`; the local `release.yml` is only its caller. Reusable workflow calls use a full commit SHA; update the pin only after the shared workflow change has been tested.

| Workflow | Trigger | Result |
|---|---|---|
| `validate.yml` | Pushes to branches other than `main`; pull requests | Runs SUSHI and stores generated FSH files as a short-lived artifact. |
| `pr-qa.yml` | Pull request opened, synchronized, or reopened | Builds the IG and posts a QA summary comment. Review the report even if the workflow job succeeds. |
| `publish.yml` | Push to `main`, `develop`, `feature/**`, or `support/**`; manual run | Builds the branch and deploys it to this repository's GitHub Pages. `main` uses the site root; other branches use `branches/<branch-slug>/`. |
| `cleanup.yml` | Branch deleted | Removes that branch's build from `gh-pages`. |
| `release.yml` | Version tag, or manual run | Builds and packages the IG in this repository. A tag creates a GitHub Release; a manual run creates workflow artifacts only. |

The default terminology server is FHIR R4. If an IG targets R5, update `tx-server` in `publish.yml` and `pr-qa.yml`, and pass it to the release workflow:

```yaml
jobs:
  release:
    uses: regionstockholm/fhir-ig-workflows/.github/workflows/prepare-release.yml@<version-or-commit>
    with:
      tx-server: https://tx.fhir.org/r5
```

## Release preparation and manual publication

The current release workflow is intentionally independent of `regionstockholm/pub`: it does not clone, read, write, or need credentials for that repository.

Before tagging:

1. Set the release version in `sushi-config.yaml`.
2. Add the corresponding change entry to `input/pagecontent/version-history.md`.
3. Set a new release description in `publication-request.json`. Choose `milestone` for the latest/current release or `working` for a version that should not replace the current one.
4. Pin dependencies to published package versions and check the IG build.
5. Run **Actions → Prepare IG release → Run workflow** on a branch if you want to inspect the generated artifact without creating a GitHub Release.

For a versioned release, create and push a tag exactly matching `version`, without a `v` prefix:

```bash
git tag -a 1.0.0 -m "1.0.0"
git push origin 1.0.0
```

The workflow checks the tag and release metadata, builds the IG, and creates a GitHub Release in the IG repository with:

- `<package-id>-<version>-publication.zip`, whose paths are rooted at `docs/fhir/implementationguide/<name>/` in `regionstockholm/pub`;
- `<package-id>-<version>.tgz`, the FHIR package; and
- the resolved `publication-request.json`.

### What is in the publication ZIP?

The ZIP contains the generated website files, not a second set of source files. Its structure depends on `mode`:

- **`milestone`** includes the release in a version directory and another copy in the IG's root directory. The root copy is intended to show the current release; the versioned copy lets readers return to that specific release later.
- **`working`** includes only the version directory, so it does not replace the current release in the IG root. This can be used for a release candidate or an older support version.

For example, after publishing `1.0.0` and then `1.1.0` as milestones, the files in `pub` could look like this:

```text
docs/fhir/implementationguide/example/
├── index.html       # Current release, 1.1.0
├── 1.0.0/           # Earlier release
└── 1.1.0/           # Versioned copy of the current release
```

Each ZIP contains only its own release, not every earlier release. Older version directories remain available only if they are kept in `pub` and served by the website. A `working` release would add its version directory without changing the root copy.

### Transfer the files to `pub`

Download and review `<package-id>-<version>-publication.zip`, then unpack it at the root of a checkout (local copy) of `regionstockholm/pub`. Transfer the complete ZIP contents: for a milestone this includes both copies. Keep earlier version directories if they should remain available, and review overwritten files and the Git changes before submitting them. Unpacking does not remove obsolete files automatically.

The separate `.tgz` is a FHIR package, and `publication-request.json` describes the release; neither is the publication ZIP to unpack. Commit and submit the changes through the `pub` review process, or coordinate with its maintainers if you do not have write access.

### Change history and version lists

Edit `input/pagecontent/version-history.md` in the IG repository to describe the changes in each release. It becomes the `version-history.html` page in the built IG and travels with the generated website. For a website that only needs to show the current guide and explain its changes, this page may be sufficient without a separate version list.

The manual handoff does **not** generate or update `package-list.json` (a machine-readable version list) or `history.html` (a separate page for navigating versions). These are different from the authored `version-history.html` page. Version directories may still be accessible without them, but readers need links or the addresses to find them. Agree separately on version-list, catalog, and external FHIR registry requirements; other publication processes may have their own requirements.

The longer-term goal is to automate the handoff/publication to `pub` once the required repository ownership and access are arranged.

## Development in GitHub Codespaces

Select **Open in GitHub Codespaces** above to open this repository in a browser-based VS Code environment. The dev container automatically installs HL7's FHIR Shorthand extension, providing syntax highlighting and other editor support for `.fsh` files. In a repository created from this template, you can also select **Code → Codespaces → Create codespace on main**.

The extension supports authoring. GitHub Actions installs the build tools automatically; the local tool installation below is only needed if you choose to build on your own machine.

## Local development

Prerequisites: Git, Node.js 20+, Java 17+, Ruby, and Jekyll.

```bash
npm install -g fsh-sushi
gem install jekyll
mkdir -p input-cache
curl -fsSL https://github.com/HL7/fhir-ig-publisher/releases/latest/download/publisher.jar \
  -o input-cache/publisher.jar

sushi .
java -jar input-cache/publisher.jar -ig ig.ini
```

The rendered IG is in `output/`. Generated files and the publisher cache are ignored by Git; do not commit them.

## Repository structure

```text
.devcontainer/             Codespaces configuration and FSH editor extension
.github/
  ISSUE_TEMPLATE/          Issue forms for defects and change proposals
  workflows/               Triggers and calls to shared workflows
  pull_request_template.md Review and release checklist
docs/                      Swedish guidance on versioning and publication
publication-request.json   Description and mode for the next release
sushi-config.yaml          IG metadata, dependencies, pages, and menu
ig.ini                     IG Publisher configuration
input/
  fsh/profiles/            FHIR profile definitions
  fsh/examples/            Example instances
  pagecontent/             IG narrative pages
  includes/                IG navigation menu
```
