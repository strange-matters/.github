# Strange-Matters/.github

The organization's public profile, its default community files, and the public issue tracker for
the Strange Matters app.

- **`profile/README.md`** is the page at [github.com/Strange-Matters](https://github.com/Strange-Matters).
- **The community files** (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`,
  `ACCESSIBILITY.md`) and the issue forms in `.github/ISSUE_TEMPLATE/` are GitHub's defaults for
  every repository in the organization that doesn't have its own, private ones included
  ([GitHub's docs](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)).
- **Issues about the app are filed here**, because the app's repositories are private.

## Making changes

Changes reach `main` through squash-merged pull requests, as in the organization's other
repositories. The "Protect main" ruleset requires signed commits and the `gitleaks (new commits)`
check.

Once per clone, turn on the pre-commit secret scan (it needs `brew install gitleaks`):

```sh
git config core.hooksPath .githooks
```

Lint workflow changes before pushing: `actionlint` and `zizmor .github/workflows`.
