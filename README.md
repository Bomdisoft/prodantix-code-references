# Prodantix code references

Uploads where each Prodantix flag key appears in the repository on every push to the default branch. The flag panel's Code tab then lists each file and line, and Hygiene lists archived flags still in code and live flags no code reads.

```yaml
on:
  push:
    branches: [main]
jobs:
  code-references:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: bomdisoft/prodantix-code-references@v1
        with:
          project: ${{ vars.PRODANTIX_PROJECT }}
          token: ${{ secrets.PRODANTIX_TOKEN }}
```

Any other CI runs `prodantix refs` from the command line (`cargo install prodantix-cli`). A `.prodantixignore` at the root lists path prefixes to skip.
