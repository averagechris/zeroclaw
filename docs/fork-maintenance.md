# Fork maintenance

This repository is maintained at <https://github.com/averagechris/zeroclaw> as
a fork of <https://github.com/zeroclaw-labs/zeroclaw>.

## Remotes and bookmarks

- `origin` is the maintained GitHub fork. Local `main` tracks `main@origin`.
- `upstream` is the original GitHub repository. `master@upstream` is
  fetch-only and must not be tracked by the local bookmark.
- Upstream uses `master` as its default branch; there is no upstream `main`
  bookmark.
- Fork-only CI and Dependabot branch references use `main`. Upstream-specific
  links, release tooling, and the documentation site's `master` version name
  are not general instructions to rename upstream's branch.

Refresh the upstream remote with `nix run .#fetch-upstream` or
`jj git fetch --remote upstream`. Review the resulting commits and port wanted
changes deliberately. Do not blind-merge upstream into the maintained fork.

## Review watermark

The fork was created from upstream commit `1f12418c` ("docs(developing):
record the replacement-first integration policy (#11042)") on 2026-09-22.
Upstream was screened through `726a86dfe3b3f6dffaede9de49c2786856736e13`
on 2026-10-09. The [review record](upstream-review-2026-10-09.md) accounts for
all 205 intervening commits, selected ports, exclusions, and deferred security
work. Future review starts after that tip and must carry the recorded deferred
items forward. Advance this watermark only after reviewing or deliberately
excluding every intervening upstream change.

Keep fork-specific maintenance notes here and keep upstream project guidance
in its existing documentation.

## Dependency pass, 2026-12-12

This pass covers dependency maintenance only. **The full review watermark
above has not moved.** Of the 836 commits in `726a86df..db9faf1e` (through
`db9faf1ef0b589152c621a2002e50842cd83f73c`), the selection was limited to
dependency and Nix subjects. The October security follow-ups remain open.
Do not treat the upstream 0.9.1 release, channel retirements, new runtime
contracts, or operator-facing changes as reviewed ports to this 0.8.5 fork.

- Adapted `7696bbd292` and `c66542445a` for ZIP 9. The fork only needs the
  plugin registry's fallible filename access; its updater uses `extract`.
  Kept path checks and extraction limits. Adopted `b6bad4d41e` for both
  optional probe consumers to remove the old ruzstd dependency.
- Applied the patched Wasmtime 48 family (`82a5fa1f85`), lettre floor
  (`9f5c882564`), exact base64 duplicate exception (`3773cae2d7`), and
  Ruma, TLS, QUIC, serialization and related fixes against this lockfile.
  Rustls stays at upstream's patched 0.23.46 because 0.23.49 deprecates
  the fork's provider and builder APIs. No new advisory ignores.
- Adopted the happy-dom 21 test dependency (`535f0844d7`) and compatible
  dashboard fixes. Typography pins postcss-selector-parser 6.0.10, so
  override only its parser to the patched 6.1 line rather than downgrading
  typography. Remove the override once its dependency allows 6.1.5 or newer.
- Excluded `8771a0f5eb`: the fork has no Git sources in Cargo.lock and no
  output hashes to refresh. Excluded blanket lock replacements and upstream
  CI exceptions: the feature graph differs, including retained MQTT support.

The follow-up moves Matrix SDK to 0.20 and rusqlite to 0.41.1 together.
Cargo and Nix now both bundle SQLite 3.54.1. Matrix also drops anymap2.
Ported the MQTT client migration from `ece3b744e650` without the unrelated
SOP driver changes. The optional listener keeps MQTT 3.1.1 and Rustls while
`rumqttc-v4-next` 0.34 removes the last webpki 0.102 dependency.

The webdriver exception follows `99138fb91ea3`: cookie 0.16.2 is locked but
its affected private-cookie code is not compiled. The security job checks
that the crate remains featureless even with every workspace feature enabled.
Remove that check and the matching audit entry when [webdriver updates](https://github.com/jonhoo/fantoccini/issues/334).
The [audit policy](maintainers/audit-policy.md) tracks the remaining
maintenance notices separately from vulnerability fixes.
