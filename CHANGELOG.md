# Changelog

## 0.15.0 — 2026-12-30
- Knowunity design: **its own app icon with Pavi**, the new mascot of the Studio AI (a round blue glow ball with big eyes,
  a waving arm and a star on its antenna) on the lilac tile, with the app's letters as a white badge — in the Dock /
  taskbar; in the window Pavi peeks out of the big logo tile (applogo.js, the same in every app).
- The AI is called **Pavi** everywhere: "Send to Agent Studio" now asks for a task for Pavi (agentlink.js).

## 0.14.0 — 2026-12-12
- New: **the layouts are now really built differently**, not just other corners: **Modern** has one bar for menu and
  options and the tools as a dock below the work area; **CLI** puts the menu as a status line at the bottom (like tmux)
  and starts the options bar with a prompt; **Focus** has one slim bar and the tool rail waits at the left edge until you
  point at it; **Mirrored** has the options bar below the work area; **Proton** shows the menus as a list in a sidebar on
  the left, with the big action button on top. **Custom** combines all of it (menu bar top / bottom / sidebar / pill, one
  or two bars, options bar top / bottom, tool rail left / right / bottom / floating, corners „Pill“). The previews in the
  layout picker show the new structure.
- New: **Knowunity** theme and layout, in the style of the Knowunity app: dark night blue with its lilac accent (dark
  letters on lilac), pill buttons standing on a ledge, the menus as a floating pill tab bar at the bottom, the work area
  and panels as big rounded cards, heavy headings. The app logo follows the theme.

## 0.13.1 — 2026-11-30
- Fixed: with many open tabs the right panel / dock no longer gets pushed out of the window (layouts with the panels beside the work area, e.g. Focus, Proton, Custom).

## 0.13.0 — 2026-11-25
Git blame and file history (P-004):
- Git → Annotate with Git Blame: the date and author of the last change in front of each block of lines, shaded by age (newer is stronger); lines you haven't committed yet are marked. Click an annotation to open that commit in the file's history. Works on the text in the editor, so unsaved changes count as not committed yet.
- Inline blame: the cursor line shows who changed it last, how long ago and the commit message, at the end of the line (Settings → Editor → View, on by default).
- Git → Show History for File…: the commits that changed the file (also across renames), each with the file's changes side by side; “Compare with Current” compares a version with the editor's text, “Copy Revision Number” copies the hash.

## 0.12.0 — 2026-11-14
What the other Studio apps got meanwhile, now in Code Studio too:
- Shared settings with all Studio apps: theme and language follow Studio Hub and the other apps (and changes here go to them); folder dialogs and “New Project” start in the shared work folder.
- Eleven more themes: CLI (Terminal) in green, amber, cyan, magenta and white, Midnight, Dusk, Graphite, High contrast, Sand and Rosé — also for the editor and the terminal. Settings → Appearance now shows the themes in three columns; Settings menu → Theme lists them all.
- Layouts next to the themes (Settings → Appearance → Layout): Adobe (as before), Custom (panels and tool rail left or right, density, corners, floating panels, status bar, font), Modern, CLI, Focus and Mirrored. With the panels on the left, their resize handle moves to their right edge.
- Theme and layout per app: “Like Studio Hub” (default) or “Only for this app”.
- Send to Agent Studio… (Code menu, right-click in the editor or the project tree): the open file, the selection or a folder goes with a task — explain, review, fix the problems the editor shows, write tests, document, or your own — to Agent Studio; Claude works in the project folder there, and the files it changed open here from the card in the corner.
- MCP server (`code-studio --mcp`, see README): project overview, files, Find in Files, symbols, runnables and formatting for Claude, ChatGPT and other MCP clients — read only.
- Not yet: the 3D layout (“3D (Beta)”, a workbench) — it is a separate to-do.

## 0.11.0 — 2026-11-12
- Live templates like in JetBrains IDEs (P-006): type an abbreviation and press Tab — `fn`, `test`, `tmod`, `if`, `for`, `match`, `log` (println! / print / console.log …), `ifmain`, `iferr`, `psvm`, `html5`, `table` … — then Tab moves through the parts to fill in. They also appear in the suggestions, now even while a language server is running. Sets for Rust, Python, JavaScript/TypeScript, Go, C/C++, C#, Java, Shell, Lua, Ruby, PHP, Markdown and HTML.
- Postfix completion: after an expression type a dot and the template — `value.if` → `if value { }`, `x.dbg` → `dbg!(x)`, `items.for` → loop, `done.not`, `name.log` → `console.log(name)`, `user.nn` → null check, `expr.return`, `.let` / `.const` / `.var` … (Rust uses rust-analyzer’s own postfix suggestions when it runs).
- Code → Surround With… (Ctrl+Alt+T): puts the selection — or the current line — into if / for / try / a block / a function, a Markdown code block or bold, an HTML tag …; 1–9 picks directly.
- Settings → Templates (also Code → Live Templates…): switch templates on and off, change the built-in ones (undo the changes any time) and add your own for any language — or for every language. Export them as a small JSON file and import it on another PC.

## 0.10.2 — 2026-11-03
- Fix (macOS): the app no longer asks again and again for access to your Documents folder (or Desktop, Downloads). The app is now signed as a whole, so macOS can remember your answer. After an update, macOS may ask once more.

## 0.10.1 — 2026-10-15
- App icon with a picture of what the app does, like Slides and Plan Studio; the window and taskbar icon is now the same picture.

## 0.10.0 — 2026-10-11
- Format on save (Settings → Editor → On save): Ctrl+S formats changed files with the project’s own tool — rustfmt (with the crate’s edition), gofmt, Ruff or Black, Prettier (when the project or PATH has it), clang-format — using your config files; otherwise the language server’s or the editor’s formatter. Autosave doesn’t format, so nothing jumps while you type. Code → Reformat Code (Ctrl+Alt+L) uses the same tools.
- Linters: after saving, ESLint (the project’s) and Ruff results appear as squiggles and in the Problems panel, with “Fix all … problems in the file” as a quick fix (Code → Fix Linter Problems). For Rust, rust-analyzer can check with Clippy instead of cargo check (setting); Code → Apply Clippy Fixes runs `cargo clippy --fix`.
- Code → Optimize Imports (Ctrl+Alt+O) through the language server (Ruff for Python).
- A missing formatter is mentioned once, with its install command.

## 0.9.0 — 2026-10-11
- Autocomplete for more languages: Code Studio now uses the language servers for Go (gopls), C/C++ (clangd), C# (csharp-ls), Java (jdtls), PHP (Intelephense), Shell (bash-language-server), YAML, Lua, Ruby (ruby-lsp) and Markdown (Marksman) when they are installed — the status bar shows the install command for a missing one.
- Without a language server, suggestions still include the language’s keywords, common snippets (fn, test, if, for, match, iferr, def, class, main …; Tab moves through the parts) and the words of open files of that language — for Rust, Python, Go, C/C++, C#, Java, PHP, Shell, Lua, Ruby, SQL, Kotlin, Swift and more.

## 0.8.0 — 2026-10-11
- Run & test from the code: a ▶ next to the line numbers at `fn main`, every test and test module (Rust `#[test]`, Python `test_…` / test classes / `__main__`, Go `TestXxx` / `main`, JavaScript/TypeScript `test` / `it` / `describe` with Jest, Vitest or node:test). Click runs exactly that; right-click saves it as a run configuration or copies the command.
- After a run the ▶ turns green or red (a module is green when all its tests passed). The new Tests tab in the bottom panel lists passed and failed tests (click one to jump to it), with “Rerun failed” for cargo, pytest and go and “Rerun”. Test commands from run configurations are read the same way.

## 0.7.0 — 2026-10-11
- Git (stage 3b), through the installed git: a Git panel (Alt+0) lists changed files — tick a file to stage it — with the commit message below (Ctrl+Enter or Ctrl+K commits; “Amend last commit”). Click a file for the differences since the last commit; right-click to stage/unstage, open or discard changes.
- The status bar shows the branch with ↑ commits to push and ↓ to pull; click it to switch branches, create one, pull, push or fetch. Push (Ctrl+Shift+K) and pull (Ctrl+T) run in a bottom-panel tab, so prompts and messages are visible.
- Changed lines get a colored mark next to the line numbers (added, changed, removed); changed files are colored in the project tree.

## 0.6.0 — 2026-10-11
- Run configurations (stage 3a): the toolbar has a configuration list with ▶ Run (Shift+F10) and ■ Stop (Ctrl+F2). Code Studio finds what the project offers — cargo run/test/build (also in subfolders like src-tauri), npm/pnpm/yarn/bun scripts, go, python, make targets, dotnet — and you can add your own commands (Run → Edit Configurations…, saved with the project).
- Run → Run Current File (Ctrl+Shift+F10) for Python, JavaScript/TypeScript, Go, Ruby, PHP, Perl, Lua, shell and PowerShell files.
- Each configuration runs in its own tab of the bottom panel (▶ running, ✓ exit code 0, ✗ error); running it again restarts it there; changed files are saved first. Positions like src/main.rs:12:5 in the output open the file.

## 0.5.0 — 2026-10-11
- New: Settings → Shortcuts. Every menu command can get its own key: click it and press the new combination (with Ctrl or Alt, or a function key); Backspace removes a shortcut, ↺ or “Reset all” brings the defaults back. A key that another command used is moved (you get a note); system keys like Copy stay fixed. Menus, tooltips and Help → Keyboard Shortcuts show your keys.

## 0.4.0 — 2026-10-11
- New: Auto-hide bars (View menu, or Settings → General). The menu bar, toolbar, tool rail and status bar leave the window and slide in when the mouse touches their edge; they stay while a menu is open or you type in them. Alt alone shows the top bars (Escape or a click elsewhere hides them).

## 0.3.0 — 2026-10-11
- Spelling & grammar check, German and English, entirely on your PC: comments in code — and the whole text of Markdown and plain-text files — get squiggles for unknown words and grammar hints. Strings and code are skipped; words that also occur as identifiers in the file count as known.
- Fixes in the right-click menu and in Quick Fix (Ctrl+.): suggestions, “Add to dictionary” (a personal dictionary shared by all Studio apps), “Ignore”.
- Settings → Editor → Spelling & grammar: Automatic (German + English), German, English or Off.
- The portable .zip now includes the dictionaries (separate files with their own licenses, see dictionaries/README.md); the bare portable .exe has no spell check.

## 0.2.6 — 2026-10-11
- Search Everywhere: matching and ranking of files, symbols and actions now run in the Rust core (same results as before; the project file list no longer travels to the UI for every keystroke).

## 0.2.5 — 2026-10-11
- Symbols (Structure panel, Go to Symbol, breadcrumb) are now found by the Rust core.
- Fixed: the Structure panel of JSON files was always empty — it now lists the top two levels of keys.
- Fixed: Rust functions named `new` were missing from the Structure panel.
- Fixed: HTML sections with an id now show it (e.g. `section#intro`).

## 0.2.4 — 2026-10-11
- The English and German texts are now language files (src-tauri/i18n) delivered by the app's Rust core instead of being part of the JavaScript.

## 0.2.3 — 2026-10-10
- Toolbar and tool-rail buttons no longer stay outlined when their panel is open — like in Markdown Studio; the panel tabs show what's open.

## 0.2.2 — 2026-10-10
- Icon fades swapped: dark themes now show the dark fade and light themes the light fade — in the menu bar, on the start screen and in the taskbar.

## 0.2.1 — 2026-10-10
- The app icon follows the theme: a light fade in dark themes, a dark fade in light themes — in the menu bar, on the start screen and in the window/taskbar icon.
- All Studio icons now have exactly the same rounded corners.

## 0.2.0 — 2026-10-10
- Code intelligence through language servers (stage 2): autocomplete across files, documentation on hover (Ctrl+Q), parameter info (Ctrl+P), Go to Declaration (Ctrl+B / Ctrl+Click) and Implementation (Ctrl+Alt+B) — also into other files, Find Usages (Alt+F7), Rename everywhere (Shift+F6), quick fixes (Alt+Enter), Reformat Code with the language's formatter.
- Live errors and warnings in the editor and in the new Problems panel (Alt+6); counts in the status bar.
- Supported: Rust (rust-analyzer), Python (Pyright) and TypeScript/JavaScript (typescript-language-server). The status bar shows the server's state (e.g. indexing) and offers to install a missing one in the terminal.
- Fixed: files could open twice when a path was spelled with a lower-case drive letter.
## 0.1.0 — 2026-10-10
- First version of Code Studio, the IDE of the Studio family (stage 1 of 3): same layout and themes as Markdown, PDF and Data Studio.
- Projects: open a folder or create one from a template (Rust, Node.js + TypeScript, Python, static website, empty); recent projects on the start screen; tabs and layout are remembered per project.
- Editor with Monaco (the engine of VS Code): syntax highlighting for 80+ languages, multi-cursor, folding, minimap, sticky scroll, split editor.
- JetBrains-style navigation: Search Everywhere (Double Shift), Go to File / Symbol / Action, Recent Files (Ctrl+E), Back / Forward, Go to Line, JetBrains shortcuts (Ctrl+D duplicate, Ctrl+Y delete line, Ctrl+W extend selection, Ctrl+Alt+L format, Alt+J next occurrence …).
- Project tree with file icons, new file/folder, rename, delete to the recycle bin; respects .gitignore in search.
- Find and Replace in Files with live results and preview; results panel.
- Structure and TODO panels, breadcrumb in the status bar, line endings / indentation switch.
- Built-in terminal (PowerShell on Windows, your shell on macOS/Linux), several tabs.
- Local history: every save is kept; compare any version side by side and revert.
- Saves automatically when you switch apps, close tabs or quit; reloads files changed by other programs.
