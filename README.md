# Rego in JavaScript desk round — entry

[![desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/c/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/RealOverGrow/makefun-desk-spec-rego/rank.svg)](https://make.fun/c/desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/RealOverGrow/makefun-desk-spec-rego/reward.svg)](https://make.fun/c/desk-spec-rego-20261211)

This is the whole entry for a round of the spec-rego build on make.fun: one file,
`DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`.
The entry carries no work. Points come from the leaves of the design the campaign's desk
credits while the round is open, each one a submission the desk checked on the house's
hidden cases against OPA v1.23.0's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root
licence file (this `LICENSE`), a README, and make.fun's own files under `.makefun/`; any
other file refuses the entry, since the work goes to the desk, never the entry.

## What is built

The campaign builds Rego, the policy language of the Open Policy Agent, again in plain
JavaScript (ES modules, Node.js, no dependencies, no I/O), whose public entry point is
`rego({modules, data, input, query, strict})` in `src/index.js`: it answers what
`opa eval --format json` answers for OPA v1.23.0. The house wrote its design and published
it in the campaign's repository ([spec-rego](https://github.com/makedotfun/spec-rego)):
`DESIGN.md` and `design/dag.json`, which splits the work into leaves, each one construct
of the language, one compile check or one family of builtins, with its weight, its parent
leaves and the files it owns.

This entry's leaf in this round is **L079-glob** (weight 5): `glob.match` with delimiters
(gobwas/glob semantics) and `glob.quote_meta`, sent as a pull request against the
campaign's repository from a fork. The first valid build of a leaf takes its credit.
