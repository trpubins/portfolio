<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

<!-- BEGIN:project-specific-notes -->

## Project-Specific Notes

### Version 1.4.12 (Patch Upgrade - SemVer 2.0.0)

This is a PATCH version upgrade (1.4.11 → 1.4.12) following [SemVer 2.0.0](https://semver.org/) conventions.

**Changes included in this patch upgrade:**
- Node.js upgrade from v20 to v26
- Next.js upgraded from v14.x to v16.5.3
- Security vulnerabilities addressed (critical and high severity CVEs)
- Dependency updates for compatibility with Node.js 26

**Note on React:** React 19 was attempted but reverted due to compatibility issues with `react-transition-group@4.4.5`. The library still uses `ReactDOM.findDOMNode` which was removed in React 19. React 18.3.1 is currently in use. A future upgrade to Next.js 17 (when released) will be needed to use React 19, at which point `react-transition-group` v5 should be available.

**Backwards Compatibility:** All changes in this patch are dependency-related and maintain backwards compatibility with the existing codebase.

<!-- END:project-specific-notes -->
