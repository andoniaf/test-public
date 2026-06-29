# test-public

Test fixture repository for [dependabot-core](https://github.com/dependabot/dependabot-core) devbox ecosystem support.

This repo uses [devbox](https://www.jetify.com/devbox) with intentionally outdated package versions to exercise the dependabot update checker and file updater locally via:

```
ALLOW_BETA_ECOSYSTEMS=true bin/dry-run.rb devbox andoniaf/test-public
```

## Pinned packages (intentionally outdated)

| Package | Pinned version | Latest |
|---------|---------------|--------|
| `ripgrep` | 13.0.0 | 15.1.0 |
| `jq` | 1.6 | 1.8.1 |

These packages are selected to exercise two different manifest constraint shapes:
- `ripgrep@13.0.0` — exact version pin
- `jq@1.6` — pinned-minor constraint
