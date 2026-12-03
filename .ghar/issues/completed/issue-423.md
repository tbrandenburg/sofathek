# Investigation: 🚨 Security: 2 critical/high vulnerabilities found in dependencies

**Issue**: #423 (https://github.com/tbrandenburg/sofathek/issues/423)
**Type**: BUG
**Investigated**: 2026-12-03T04:49:06Z

### Assessment

| Metric     | Value  | Reasoning                                                                 |
| ---------- | ------ | ------------------------------------------------------------------------- |
| Severity   | HIGH   | Both advisories are critical/high, but affected packages are transitive dev/tooling deps (`cross-spawn` via eslint/execa/foreground-child, `ws` via jsdom) with no evidence of runtime exploitation in this Linux-hosted app. |
| Complexity | LOW    | Remediation is limited to dependency/lockfile updates and verification; `npm audit fix --dry-run` indicates non-breaking patched versions are available. |
| Confidence | HIGH   | `npm audit --json` confirms both GHSA IDs in current lockfile, exact installed versions, dependency paths, and `fixAvailable: true`. |

---

## Problem Statement

`npm audit` reports two critical/high dependency vulnerabilities in the current workspace lockfile: `cross-spawn@7.0.6` (GHSA-ghv9-86vm-4v8m, critical, CWE-78) and `ws@8.21.2` (GHSA-37g9-w4hg-h9qr, high, CWE-400/CWE-770). Both are transitive dependencies and npm reports non-breaking fixes available.

---

## Analysis

### Root Cause / Change Rationale

The root cause is stale transitive resolutions in `package-lock.json`. The vulnerable packages are not direct dependencies in `package.json`, `backend/package.json`, or `frontend/package.json`; they are pulled in by tooling dependencies. Because the lockfile pins vulnerable versions, `npm ci`/installs reproduce the vulnerable graph.

### Evidence Chain

WHY: Security audit reports critical/high vulnerabilities.
↓ BECAUSE: Lockfile resolves vulnerable transitive versions.
Evidence: `package-lock.json:5312` - `"node_modules/cross-spawn": { "version": "7.0.6", ... }`
Evidence: `package-lock.json:8627` - `"node_modules/ws": { "version": "8.21.2", "dev": true, ... }`

↓ BECAUSE: Vulnerable versions are required by existing deps.
Evidence: `package-lock.json:6246` - eslint depends on `"cross-spawn": "^7.0.2"`
Evidence: `package-lock.json:6413` - execa depends on `"cross-spawn": "^7.0.3"`
Evidence: `package-lock.json:6710` - foreground-child depends on `"cross-spawn": "^7.0.6"`
Evidence: `package-lock.json` jsdom depends on `"ws": "^8.18.0"` (confirmed via package scan: `node_modules/jsdom -> ws ^8.18.0`)

↓ ROOT CAUSE: Dependency graph has not been updated to patched releases (`cross-spawn >=7.1.0`, `ws >=8.23.0`).
Evidence: `npm audit --json`:
```json
"cross-spawn": {"severity":"critical","range":"7.0.0 - 7.0.6","fixAvailable":true,"via":[{"source":1250823,"name":"cross-spawn","title":"cross-spawn: Command injection on Windows when spawning batch files","url":"https://github.com/advisories/GHSA-ghv9-86vm-4v8m"}]}
"ws": {"severity":"high","range":"8.0.0 - 8.22.2","fixAvailable":true,"via":[{"source":1251030,"name":"ws","title":"ws: Memory exhaustion DoS via unbounded automatic pong responses","url":"https://github.com/advisories/GHSA-37g9-w4hg-h9qr"}]}
```

### Affected Files

| File | Lines | Action | Description |
| ---- | ----- | ------ | ----------- |
| `package-lock.json` | 5312, 6246, 6413, 6710, 8627 (current refs) | UPDATE | Regenerate lockfile resolutions so `cross-spawn` and `ws` resolve to patched versions; minimize unrelated churn. |
| `package.json` | N/A | MAYBE UPDATE | Only if `npm audit fix` cannot remediate transitives cleanly; consider targeted `overrides` as last resort, with justification. |
| `backend/package.json` | N/A | NO CHANGE expected | No direct cross-spawn/ws dependency; workspace covered by root lockfile. |
| `frontend/package.json` | N/A | NO CHANGE expected | No direct cross-spawn/ws dependency; `ws` comes through jsdom dev graph. |

### Integration Points

- `package-lock.json` is consumed by `npm ci` in CI (`.github/workflows/ci.yml:31,58,83,110` uses `npm ci`).
- `eslint` (root/backend/frontend dev tooling) depends on `cross-spawn`; lint commands exercise this path.
- `execa` and `foreground-child` depend on `cross-spawn`; used by tooling graph.
- `jsdom` (frontend dev/test dependency) depends on `ws`; frontend tests/Vitest/jsdom environment exercise this path.
- No production runtime import of `ws` or `cross-spawn` found in app source; risk is primarily supply-chain/dev/CI tooling.

### Git History

- **Introduced**: Not a single recent regression commit; lockfile currently at `c8b7602` (2026-12-02, "Merge pull request #418...") contains pinned vulnerable transitive versions.
- **Last modified**: `package-lock.json` last touched in `c8b7602`.
- **Implication**: Dependency drift/vulnerability exposure, not a functional code regression. Fix should be a targeted dependency refresh with validation.

---

## Implementation Plan

### Step 1: Capture baseline and confirm vulnerable packages

**File**: `package-lock.json` (read-only baseline)
**Action**: VERIFY

**Commands:**
```bash
npm audit --json > /tmp/audit-before.json
npm ls cross-spawn ws --workspaces --all
```

**Why**: Establish reproducible before-state and confirm only the two named advisories are being targeted (or document any additional changes).

---

### Step 2: Apply minimal remediation

**File**: `package-lock.json`
**Action**: UPDATE

**Preferred approach:**
```bash
npm audit fix --package-lock-only
# or npm audit fix if lock-only does not update resolved tree appropriately
```

**Expected resolution (verified by dry-run):**
```text
cross-spawn 7.0.6 -> 7.1.2 (patched, >=7.1.0)
ws 8.21.2 -> 8.23.1 (patched, >=8.23.0)
```

**Why**: `npm audit fix --dry-run` reported patched versions available for both advisories. Lockfile-only/minimal fix avoids unnecessary dependency churn. If audit fix updates unrelated vulnerable packages, scope that explicitly and confirm tests/lint pass; do not use `--force` without reviewing breaking changes.

**Fallback if needed:**
```json
// package.json "overrides" only if audit fix cannot resolve transitives
"cross-spawn": ">=7.1.0",
"ws": ">=8.23.0"
```
Use overrides only as a last resort and document why.

---

### Step 3: Verify advisories are resolved

**File**: `package-lock.json`
**Action**: VERIFY

**Commands:**
```bash
npm audit --json > /tmp/audit-after.json
jq '.vulnerabilities["cross-spawn"], .vulnerabilities["ws"]' /tmp/audit-after.json
npm ls cross-spawn ws --workspaces --all
```

**Why**: The issue is only fixed when the specific GHSA advisories are no longer reported for installed versions.

---

### Step 4: Run project validation

**File**: N/A (validation)
**Action**: VERIFY

**Commands:**
```bash
make lint
make test
```

**Why**: Dependency updates can affect eslint/jest/vitest/jsdom toolchains. AGENTS.md requires lint/tests before commit; validation prevents security fix regressions.

---

## Patterns to Follow

**From codebase - mirror these exactly:**

```json
// SOURCE: package.json:70-86
// Existing override pattern for transitive dependency pinning - use same style only if fallback is required
"overrides": {
  "js-yaml": ">=3.15.2 <4.0.0 || >=4.3.2",
  "picomatch": ">=2.3.2",
  "handlebars": ">=4.7.10",
  "path-to-regexp": "0.1.13",
  "brace-expansion": ">=5.0.12",
  "nanoid": ">=3.3.18 <4.0.0",
  "qs": "6.16.0",
  "express": {
    "qs": "6.16.0"
  },
  "formidable": {
    "qs": "6.16.0"
  },
  "superagent": {
    "qs": "6.16.0"
  },
  "vite": "^6.4.5"
}
```

```yaml
# SOURCE: .github/workflows/ci.yml:31,58,83,110
# CI uses npm ci; lockfile updates are the authoritative fix path
- name: Install dependencies
  run: npm ci
```

---

## Edge Cases & Risks

| Risk/Edge Case | Mitigation |
| -------------- | ---------- |
| `npm audit fix` updates unrelated packages, creating noisy/breaking diff | Prefer `--package-lock-only` first; inspect diff; run `make lint` and `make test`; avoid `--force`. |
| `cross-spawn` fix affects CLI tooling behavior on Windows | Advisory is Windows command-injection specific; patch is semver minor/patch in 7.x. Validate lint/test in CI/Linux; note Windows-specific advisory in PR. |
| `ws` is a transitive jsdom dep; major behavior differences unlikely but possible in tests | Verify frontend tests pass; jsdom requires `^8.18.0` and patched 8.23.x satisfies range. |
| Audit totals differ from issue body over time | Record before/after audit metadata with timestamps/commands; focus acceptance on the two named GHSAs being absent. |
| Overrides can pin too broadly | Use overrides only if audit fix cannot remediate; prefer minimal version range and remove when upstream catches up. |

---

## Validation

### Automated Checks

```bash
npm audit --json
jq '.vulnerabilities["cross-spawn"], .vulnerabilities["ws"], .metadata.vulnerabilities' <(npm audit --json)
npm ls cross-spawn ws --workspaces --all
make lint
make test
```

### Manual Verification

1. Confirm `npm audit --json` reports no `GHSA-ghv9-86vm-4v8m` / `GHSA-37g9-w4hg-h9qr` findings and `cross-spawn`/`ws` are >= patched versions.
2. Confirm CI-equivalent install path (`npm ci`) works with updated lockfile and lint/test pass.

---

## Scope Boundaries

**IN SCOPE:**

- Remediate `cross-spawn` GHSA-ghv9-86vm-4v8m and `ws` GHSA-37g9-w4hg-h9qr.
- Lockfile/dependency metadata updates required for those fixes.
- Validation evidence for lint/tests/audit.

**OUT OF SCOPE (do not touch):**

- Unrelated moderate vulnerabilities reported by `npm audit` unless required by the same minimal fix.
- `npm audit fix --force` breaking upgrades (supertest, tailwind typography, etc.) without separate review.
- Application feature code, CI workflow redesign, or adding new audit gates.

---

## Metadata

- **Investigated by**: GHAR
- **Timestamp**: 2026-12-03T04:49:06Z
- **Artifact**: `.ghar/issues/issue-423.md`

