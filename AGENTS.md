# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **In Monero-on-this-server mode, read Monero's login from its `public` volume mounted into the subcontainer, never from its `monerod` volume** — `monerod` holds the chain and `monero.conf`, and `rpc-unrestricted-login` is the login Expose Unrestricted RPC actually accepts.
- **Never take a new P2Pool signing fingerprint from the release page** — confirm it against monero-project/gitian.sigs or p2pool.io (UPDATING.md), then change `ARG P2POOL_SIGNER_FPR` and the vendored key in `assets/release-keys/` together. `verify/test.sh` (Docker + network) runs the tamper cases against the pinned release.
- **The default branch is `main`, not `master`** — the CI workflows' `branches:` name it; leave them.
