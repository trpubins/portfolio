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

### Version Management (SemVer 2.0.0)

This project follows [SemVer 2.0.0](https://semver.org/) conventions for versioning.

**When making changes, update the version in:**
- `VERSION` file (format: `vX.Y.Z`)
- `package.json` (`"version"` field)

**Version Bump Guidelines:**
- **PATCH (v1.4.x)**: Backwards-compatible bug fixes and dependency updates
- **MINOR (v1.x.0)**: Backwards-compatible new features
- **MAJOR (vX.0.0)**: Breaking changes

**Note:** This branch (`upgrade-node-26`) contains a PATCH upgrade (1.4.11 → 1.4.12) for dependency-related changes.

### Project Context

This is a portfolio website built with Next.js. The project is intended to be deployed as a **Single-Page Application (SPA) hosted as a static site**. Next.js static exports are enabled via `output: 'export'` in `next.config.js`.

**Key configuration:**
- Static export mode: enabled (`next.config.js` has `output: 'export'`)
- Node.js: 26.x (as specified in `.nvmrc` and `package.json`)
- React: 18.3.1 (react-transition-group v4 does not yet support React 19)

**Development Notes:**
- Run `npm run dev` to start the development server
- Run `npm run build` to create a static export in the `out/` directory
- When `next dev` runs, it automatically generates `AGENTS.md` for AI agents

<!-- END:project-specific-notes -->
