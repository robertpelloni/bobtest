# bobtest

**bobtest — the testing / verification category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/googletest | google/googletest | 784e0bed096412f1ce2e623283478ad0019411a8 |
| libs/catch2 | catchorg/Catch2 | d516f21139b479f28b4feb20829e8bb77c602bda |
| libs/doctest | doctest/doctest | d44d4f6e66232d716af82f00a063759e9d0e50d6 |
| libs/aflplusplus | AFLplusplus/AFLplusplus | d798677805de81b50aa8f45beb0342ae1617b9d8 |
