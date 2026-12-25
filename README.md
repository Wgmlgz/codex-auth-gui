# Codex Auth GUI

## !!! Fully AI-Generated in 5 prompts !!!

Compact Tauri desktop wrapper for [`codex-auth`](https://github.com/Loongphy/codex-auth).

The app uses the installed `codex-auth` CLI for account reads and writes. Its layout follows Frog’s desktop Codex tab, with a compact view for narrow windows.

## Screenshots

![Accounts and remaining usage with sample data](screenshots/main.png)

## What It Covers

- Account inventory via `codex-auth list`
- Status and usage mode via `codex-auth status`
- Account switching via `codex-auth switch <query>`
- Account switching with a full Codex GUI stop and relaunch
- Codex GUI stop, launch, and restart controls (Windows, macOS, and Linux desktop)
- Browser and device login with live instructions in **Add**. Login codes stay out of Console history.
- File, CPA, and purge imports via `codex-auth import ...`
- Multi-account removal with a confirmation dialog
- Auto-switch toggles and thresholds via `codex-auth config auto ...`
- API/local usage mode via `codex-auth config api ...`
- Cleanup via `codex-auth clean`
- Raw command console for direct CLI access

## Stack

- Tauri 2
- React 19
- TypeScript
- Vite
- Tailwind CSS 4
- shadcn-style local UI primitives
- TanStack Query

## Requirements

- Node.js 22+
- Rust stable toolchain
- `codex-auth` installed and working on `PATH`

Install the CLI if needed:

```powershell
npm install -g @loongphy/codex-auth
```

Quick sanity check:

```powershell
codex-auth --help
codex-auth status
```

## Development

Install dependencies:

```powershell
npm install
```

Run the desktop app:

```powershell
npm run tauri:dev
```

Build the frontend only:

```powershell
npm run build
```

Lint:

```powershell
npm run lint
```

Create a desktop build:

```powershell
npm run tauri:build
```

## Releases

Each push to `main` queues a GitHub Actions release. The workflow reads both
legacy `app-v` and current `v` tags and increments the minor version
(for example, `app-v0.3.2` → `v0.4.0` → `v0.5.0`). It sets the Tauri version
at build time without committing version changes. Rerunning an already
tagged commit skips publication.

After all builds pass, the workflow publishes Windows x64, Linux x64,
and macOS Intel and Apple Silicon packages with SHA256SUMS and generated
release notes. Pull requests and manual runs of **Desktop builds** produce
artifacts only. To retry a release, rerun **Publish Codex Auth GUI** on `main`.

## Notes

- The app is intended to be launched through Tauri. Running only the Vite dev server will render the UI, but Tauri command invocations will not be available there.
- The window opens at 960 × 760 and can shrink to 400 pixels wide. Available settings depend on the installed CLI version.
- The current page is hash-addressable for quick local previews:

```text
#accounts
#add
#settings
#console
```

## Project Layout

```text
src/          React UI
src-tauri/    Tauri + Rust command bridge
screenshots/  README images
```

## How It Works

The Rust layer in `src-tauri` discovers the installed `codex-auth` command and runs it as the source of truth.

- Dashboard reads come from parsed CLI output
- Mutations are executed through the CLI itself
- The GUI never edits Codex auth/account data directly

That keeps the wrapper thin, safer, and aligned with the behavior of the real CLI version installed on the machine.
