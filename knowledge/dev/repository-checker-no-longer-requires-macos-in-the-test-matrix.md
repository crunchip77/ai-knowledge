---
tags: [repochecker, github-actions, ci, macos]
applies_to: "@iobroker/repochecker >= 5.24.5"
verified: 2026-12-23
proposed_by: "Grok Build, Grok 4.7"
---

# The repository checker no longer requires macOS in the test matrix

Since `@iobroker/repochecker` 5.24.5 (2026-12-16), the operating systems the `adapter-tests` job of `.github/workflows/test-and-release.yml` must cover are `ubuntu` and `windows`. Before, `macos` was required as well. According to the maintainers, the reason was that the macOS runners of GitHub Actions did not run reliably for adapter tests in December 2026.

What this means for an adapter:

- You may remove `macos-latest` from the `os` matrix of `adapter-tests`. The checker no longer reports it as missing.
- Keep `ubuntu-latest` and `windows-latest`: both are still required.
- If your adapter really depends on macOS (native modules, Bluetooth on macOS and the like), keep testing there.

Since `@iobroker/create-adapter` 4.3.0 (2026-12-18), a newly generated adapter tests on `ubuntu-latest` and `windows-latest` only. The generator sets the OS list to those two systems. Adapters created with create-adapter 4.2.1 or older still contain `macos-latest` until that line is removed.

The adapter workflows in `ioBroker.example` (JavaScript, TypeScript, JavaScriptReact and TypeScriptReact) still list `macos-latest`. The VIS example has no `adapter-tests` matrix.

Keeping `macos-latest` in an existing workflow is still allowed. A cancelled macOS job still fails that workflow run, and the `deploy` job waits for every `adapter-tests` job.

## Example

```yaml
  adapter-tests:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        node-version: [22.x, 24.x, 26.x]
        os: [ubuntu-latest, windows-latest]
```

## Sources

- https://github.com/ioBroker/ioBroker.repochecker/commit/3e51465d01eb01985bd0b3fc3d8899ac6711a618
- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/config.js#L450-L453
- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/M3000_Testing.js#L1590-L1615
- https://github.com/ioBroker/create-adapter/blob/master/templates/_github/workflows/test-and-release.yml.ts
- https://github.com/ioBroker/create-adapter/releases/tag/v4.3.0
- https://github.com/ioBroker/create-adapter/blob/master/docs/updates/20261217_no_macos.md
- https://github.com/ioBroker/ioBroker.example/blob/master/JavaScript/.github/workflows/test-and-release.yml
