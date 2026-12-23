# AGENTS.md

Instructions for AI agents (Claude, Gemini, others) working on `luapp`. `CLAUDE.md` and `GEMINI.md` are symlinks to this file.

## What `luapp` is

- `luapp` is a complete platform for building desktop apps in **Luau** (Roblox's typed Lua). It renders 100% on the GPU (`wgpu`), runs apps in a capability sandbox, and is Linux/Wayland-first, designed to be portable later.
- It consists of:
  - the runtime (`libluapp`);
  - a minimal end-user launcher (`luapp <app>`);
  - a developer toolchain (`luapp-dev`: new, run/watch, test, check, build, symbolicate, lsp, doctor);
  - the UI toolkit (`@luapp/ui`);
  - ELF packaging (compiled bytecode in a `.luapp` section);
  - docs and luau-lsp editor support.
- The core is general-purpose; the long-term goal is a full desktop shell written in Luau.
- The **web browser is the reference example app** (`examples/browser/`). It embeds WPE WebKit (≥ 2.54) through the `@luapp/web` module. Its chrome, UI, and UX are written in Luau **by the project owner, by hand**.

## Rules

0. **The core is general-purpose.** Never put browser-specific or other domain-specific concepts into core crates or core modules. Domains (`@luapp/web`, future `@luapp/shell`, …) are modules on the module API, gated by per-app `luapp.toml` capabilities.
1. **Do not touch `examples/browser/luau/`.** The owner writes it by hand. Edit it only when the owner asks for a specific change.
2. **English only.** This covers code, identifiers, docs, commits, and error messages.
3. **No explanatory comments in code.** Code must explain itself through naming and structure. Only three kinds of comment are allowed:
   - Doc comments on items: Rust `///` and `//!`; Luau `---` with `@param`/`@return`/`@error`.
   - `// SAFETY:` on every `unsafe` block.
   - `// HACK: <what, why not the plain version, when removable>` (in Luau, `-- HACK:`) on any obscure trick or performance workaround.

   Reasons, trade-offs, and history go in `docs/` (ADRs, maintainer guides, `ARCHITECTURE.md`).
4. **Docs are part of done.** No API, event, or engine change is complete until all of these are written or updated:
   - The reference docs, with a correct example and a wrong-usage example that shows the exact error.
   - The typed stubs in `types/`.
   - The relevant maintainer docs.
5. **Simple over clever.** Rust code follows these rules:
   - Use plain structs, enums, and functions.
   - No custom proc-macros, and no async runtime.
   - Add a trait only when it has two implementations.
   - Justify every new dependency in `docs/maintainers/dependencies.md`.

   The goal: a human can maintain everything without AI.
6. **Strict TDD.** Write a failing test first for every behavior and every failure mode. Hostile-input tests are mandatory at every Luau, IPC, bundle, and engine boundary.
7. **Contracts are frozen.** The module APIs, the web engine API, the IPC protocol, the frame-sink contract, the bundle format, and the `libluapp` C ABI only change through an ADR in `docs/adr/`.
8. **Dependency direction.** The runtime never depends on GLib, WPE, or `luapp-web*`. `luapp-web-wpe` never depends on `luapp-wayland`. `luapp-stub` depends only on libc.
9. **Respect the Luau sandbox.**
   - The VM runs in sandbox mode, and the API is only reachable through `require("@luapp/<module>")`. There are no API globals.
   - App code can never load code at run time. Only the runtime loads bytecode, and only from validated bundles.
   - The Luau JIT is never enabled.
   - Every new capability is an explicit, documented module.
10. **The UI never waits for Luau.** Luau runs on its own thread, never on the UI thread. It changes the UI through atomic transactions and reads UI state from non-blocking snapshots. Key routing to WebViews and text fields happens on the UI thread. Events reach Luau only through a queue, so there is no re-entry.
11. **Use safe defaults.** An unanswered engine request (a dropped handle) is denied or cancelled. A half-written app must never hang a page or grant a permission.
12. **Concurrency and native code.** Use `@luapp/task` for waiting and `@luapp/worker` (isolated states, data copied) for heavy work. When an app needs native code, first add a core module. Otherwise, write a compiled-in Rust extension. Never add a Luau FFI, and never load native code at run time.
13. **Packaging.** `luapp` stays a tiny end-user launcher; developer features go in `luapp-dev`. Bundles contain compiled bytecode and assets, never source. Obfuscation is never presented as protecting secrets. "Standalone" means only glibc in `DT_NEEDED`; GPU libraries are loaded via `dlopen`.
14. **Portability.** Only Linux is implemented, but portable crates must compile for macOS, Windows, and FreeBSD (CI `cargo check`).
    - No `#[cfg(target_os)]` code and no OS-specific dependencies outside backend, transport, and capability-provider crates.
    - No fds, POSIX paths, signals, or XDG names in `@luapp/*` APIs.
    - Platform-only features are reported as capabilities with teaching errors.

## Environment notes

- The primary development and test target is Fedora Asahi Remix (`aarch64`, 16 KiB pages, SELinux enforcing) with Sway; x86_64 Linux is also supported.
- **Do not run Nix-built WebKit/EGL binaries against the GPU on non-NixOS hosts.** They cannot load the host Mesa driver and crash with `EGL_BAD_PARAMETER`. Build WPE and anything that touches EGL/GBM against host libraries, or use the Flatpak build.
- WPE WebKit is not packaged by most distributions, so the project builds it (`packaging/wpe-build/`). Kumo (`git.sr.ht/~undeadleech/kumo`) is the reference for the WPE embedding approach.
- The browser is distributed as a Flatpak. Other `luapp` apps ship as ELF executables on top of a native runtime install.

## Style and checks

- Formatting and linting: `.editorconfig`, `rustfmt.toml` (width 100), `[workspace.lints]` + `clippy.toml`, `stylua.toml` (`syntax = "Luau"`, `call_parentheses = "None"`), and `luau-analyze` in strict mode.
- Before proposing a change, run the full local CI. It must pass: fmt, clippy `-D warnings`, stylua, `luau-analyze`, the dependency-direction check, the portability `cargo check`, `cargo test --workspace`, doc tests, the docs-example checks, and the stub/registration parity check.
- Use short-lived branches. Commit only when the owner asks.

## Where things live

| Path | Contents |
|---|---|
| `crates/` | Rust crates; `crates/wpe/` holds the GIR-generated bindings |
| `luau/ui/` | `@luapp/ui` DSL |
| `types/` | luau-lsp stubs |
| `examples/` | `hello`, `bar`, `browser` |
| `examples/browser/luau/` | Browser chrome (**owner-only**) |
| `docs/luau/` | User-facing docs |
| `docs/maintainers/` | Maintainer guides |
| `docs/adr/` | Decisions |
| `packaging/` | WPE build, Flatpak, SELinux |
