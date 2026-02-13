# github-action-python-setup

Setup ACROSS python environment for CI.

## Usage

```yaml
jobs:
  setup:
    runs-on: ubuntu-latest
    steps:
      - uses: NASA-ACROSS/github-action-python-setup@v1
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}
```
