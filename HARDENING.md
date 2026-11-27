<!-- markdownlint-disable -->

# Hardening Report: t3chguy--wait-on-check-action/18541021811b56544d90e0f073401c2b99e249d6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **t3chguy--wait-on-check-action/18541021811b56544d90e0f073401c2b99e249d6** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Two composite action steps in action.yml point to version tags instead of full 40-character commit SHAs: 'uses: ruby/setup-ruby@v1' and 'uses: actions/cache@v3'. A tag can be moved to different code later.

Locations:

- `action.yml:49`
- `action.yml:54`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned ruby/setup-ruby@v1 to 145243922b4465b78e04dd66294782c7de45901f and actions/cache@v3 to 6f8efc29b200d32929f49075959781ed54ec270c in action.yml, keeping tag comments.

