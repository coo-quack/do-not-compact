## v1.1.8 (2026-12-29)

### Maintenance

- Publish with Node.js 26.15.1 (#86, #88, #89)
- Update actions/create-github-app-token to v3.5.0 (#83, #90) and actions/setup-node to v7.2.0 (#87)

The hooks have not changed since 1.1.0.

## v1.1.7 (2026-11-20)

### Maintenance

- Keep automated pull requests up to date with `develop`
- Publish with Node.js 26.13.1 (#75, #76, #77, #78, #81)
- Update actions/create-github-app-token to v3.3.0 (#74)

The hooks have not changed since 1.1.0.

## v1.1.6 (2026-10-13)

### Fixes

- `.claude-plugin/plugin.json` stayed at 1.1.0 while 1.1.1 to 1.1.5 were released, so `claude plugin update` reported installed copies as current. It now carries the package version, and CI fails when the two disagree (#70). The hooks have not changed since 1.1.0

## v1.1.5 (2026-10-10)

### Maintenance

- Publish to npm only from a job in the `npm-release` environment, which only `main` can deploy to (#65)
- Update actions/setup-node to v7.1.0 in CI (#64)

## v1.1.4 (2026-09-26)

### Maintenance

- Publish to npm with trusted publishing (OIDC) instead of a long-lived token (#60)

## v1.1.3 (2026-09-26)

### Maintenance

- Update Node.js to v24.21.0 in CI (#56, #55)

## v1.1.1 (2026-03-31)

### Security

- Add `minimumReleaseAge` to renovate.json to prevent supply chain attacks
  - Waits 7 days before auto-merging dependency updates
  - Reduces risk of package takeover attacks
  - Blocks immediate auto-merge of newly published packages

## v1.1.2 (2026-08-18)

### Fixes

- Mint an app token for the marketplace sync workflow, which had been failing to authenticate (#47)

### Maintenance

- Update Node.js to 24.19.0 in CI (#50, #51), actions/setup-node to v7 (#41)
- Pin dependencies and extend the shared Renovate preset (#43, #44, #42)

---

# Changelog

## v1.1.0

- Add marketplace sync to release workflow
- Make marketplace sync step non-blocking
- Update installation instructions to match marketplace format
- Fix sync check to use merge-base --is-ancestor
- Simplify backport workflow with checkout -B and concurrency

## v1.0.0

- Initial release as npm package
- Reload CLAUDE.md files after context compaction
- Collect files from `~/.claude/CLAUDE.md` and directory hierarchy
- Inject as `additionalContext` via `SessionStart` hook
