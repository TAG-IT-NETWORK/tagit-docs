# Documentation review guide

Review the exact PR head against the current base in two separate passes, one for correctness and one for security. Repeat both if either revision changes.
Keep sensitive findings private under the [reporting policy](https://github.com/TAG-IT-NETWORK/.github/blob/main/SECURITY.md). Omit findings and secrets from PRs, issues, logs and artifacts.

## Code Review Rules

- Verify public examples against the documented release, including network names, permissions and API behavior. Distinguish examples and plans from supported features.
- Use fictional domains, accounts and credentials in configuration examples. Check that links and generated pages do not expose internal resources.

## Validation

Render changed pages locally. Check links and validate examples with mocked responses. Do not run commands that submit transactions or publish documentation.
Use synthetic data and existing free tools only. Never sign, deploy or publish during review. Record what passed and what could not run.
