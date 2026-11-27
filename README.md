# yume-codex

`yume-codex` is a CLI for installing a reusable Codex harness into projects.

Running the CLI in a project adds `AGENTS.md`, `.codex/` harness documents, stack rules, and project skills.

## Installation

Install globally from GitHub:

```bash
npm install -g github:mongchongguri/yume-codex
```

Or install from the Git URL:

```bash
npm install -g https://github.com/mongchongguri/yume-codex.git
```

Check the installed CLI:

```bash
yume-codex --version
yume-codex --help
```

## Basic Usage

Install the harness in the current project:

```bash
yume-codex init
```

Install the harness in another directory:

```bash
yume-codex init ./my-project
```

Overwrite existing harness files during init:

```bash
yume-codex init --force
```

## Commands

### `yume-codex init [target] [--force]`

Copies `AGENTS.md` and `.codex/` harness files into the target project.

- The default target is the current directory.
- Existing files are skipped by default.
- `--force` overwrites existing harness files, except preserved project-specific files.

### `yume-codex rebase [target]`

Reapplies the harness from the installed `yume-codex` version.

- Existing managed harness files are overwritten.
- New managed harness files are added.
- Removed managed files are pruned from the generated manifest.
- `.codex/context/description.md` is preserved when it already exists because it is project-specific.
- Project source code outside the harness is not modified.

Recommended update flow:

```bash
yume-codex update
yume-codex rebase
```

### `yume-codex doctor [target]`

Checks whether the required harness files exist.

```bash
yume-codex doctor
```

It prints `OK` when the target is valid and lists missing files otherwise.

### `yume-codex update [ref]`

Reinstalls the global `yume-codex` CLI from GitHub.

The default ref is `main`.

```bash
yume-codex update
```

A tag, branch, or commit can also be used:

```bash
yume-codex update v0.1.12
yume-codex update main
```

### `yume-codex --version`

Prints the installed CLI version.

```bash
yume-codex --version
```

### `yume-codex --help`

Prints command help and examples.

```bash
yume-codex --help
```

## Included Harness Structure

- `AGENTS.md`: top-level Codex project instructions.
- `.codex/context/`: project description, design reference context, and decision context.
- `.codex/common/rules/`: shared coding, reporting, TypeScript, versioning, encoding, and text integrity rules.
- `.codex/common/rules/frontend/`: frontend state, styling, responsive CSS, calendar, icon, and reporting rules.
- `.codex/common/patterns/`: shared code organization patterns.
- `.codex/common/design/`: shared UI design guidance.
- `.codex/stacks/react/`: React stack rules and decisions.
- `.codex/stacks/expo/`: Expo stack rules, SDK compatibility, web testing, app icon, keyboard avoidance, release test reports, and decisions.
- `.codex/stacks/react-native/`: React Native stack rules and decisions.
- `.codex/skills/`: project skills callable from Codex.
- `.codex/workflow/`: generated summary, worklog, and handoff files.

Generated `.codex/workflow/**/*.md` files are excluded from git and package distribution. Only `.gitkeep` files are included to preserve folders.

## Documentation Language

Harness Markdown files are written in English.

User-facing progress reports, completion reports, and option prompts should be written in Korean when the user is working in Korean.

## Encoding And Text Integrity

Harness rules require UTF-8 text handling and prohibit adding garbled Korean, replacement characters, or mojibake to code, comments, UI copy, logs, SQL, XML, Markdown, and configuration files.

When intended Korean wording is unclear, Codex should ask for the original text or use a neutral English placeholder instead of inventing corrupted text.

## Responsive CSS

Harness rules require new or changed CSS and layout styles to be responsive by default.

Codex should preserve existing project breakpoints and verify mobile, tablet, and desktop behavior when possible.

## Calendars And Date Pickers

Harness rules require calendar views, date pickers, date range pickers, scheduling UI, and reminder date selection to use a proven library instead of hand-built calendar behavior.

Codex should reuse the project's active UI library when it has suitable date components, default calendars to Korean locale, visually distinguish Saturdays in blue and Sundays in red, and verify stack compatibility before adding a new package.

## Design Reference Context

When `.codex/context/design-description.md` exists, Codex should read it before creating or changing UI.

The file stores project-specific design reference guidance such as layout rhythm, component styling, typography direction, interaction tone, and adapted color direction.

Visual references should guide the product feel without copying exact colors, brand palettes, logos, images, copy, or proprietary UI details.

## Included Skills

Skills are intended to be invoked explicitly with `/skill-name` or `$skill-name`.

### `/summary`

Saves a concise summary of the current conversation context.

Output:

```text
.codex/workflow/summary/YYYYMMDD-HHMMSS-summary.md
```

Includes:

- User goals and preferences
- Decisions made in the conversation
- Completed work
- Open questions
- Next steps

### `/worklog`

Saves a repository worklog based on git status, diffs, recent commits, and validation commands.

Output:

```text
.codex/workflow/worklog/YYYYMMDD-HHMMSS-worklog.md
```

Includes:

- Current branch and upstream
- Staged changes
- Unstaged changes
- Recent commits
- Commands run and results
- Files that still need commit, review, or follow-up

### `/handoff`

Saves a handoff document so another Codex session can continue the work.

Output:

```text
.codex/workflow/handoff/YYYYMMDD-HHMMSS-handoff.md
```

Includes:

- Current goal and status
- Important decisions already made
- Changed or relevant files
- Commands already run and results
- Known risks or unresolved questions
- Next recommended action

### `/read-summary`

Reads the latest file from `.codex/workflow/summary/` and continues from that context.

### `/read-worklog`

Reads the latest file from `.codex/workflow/worklog/` and continues from that repository state.

### `/read-handoff`

Reads the latest file from `.codex/workflow/handoff/` and continues from that handoff context.

### `/build-progress`

Runs long build commands with active progress reports instead of only showing that a command is running.

Use for:

- Release APK builds
- AAB builds
- Expo or React Native builds
- Gradle builds
- Long production builds or deployment commands

Main behavior:

- Report the command before it starts.
- Inspect the latest terminal output while the command runs.
- Report progress about every 30 seconds.
- Infer build phases such as dependency resolution, Expo config, Gradle configuration, JavaScript bundling, resource processing, compilation, signing, and artifact generation.
- Report the artifact path, warnings, and result when complete.

### `/expo-release-test`

Checks whether an Expo app is ready for release and saves a versioned checklist report.

Output:

```text
.codex/stacks/expo/test/<app-name>_<app-version>.md
```

Marker legend:

- `o`: checked and passed
- `!`: caution, warning, partial result, or needs review
- `x`: missing, not configured, not applicable, or not run

Main behavior:

- Detect app name from Expo config or package metadata.
- Detect app version from Expo config, package metadata, or native build metadata.
- Inspect Expo SDK compatibility, assets, icon safety, splash config, permissions, environment variables, dependencies, quality gates, and release config.
- Run available non-destructive checks such as typecheck, lint, tests, `npx expo config`, `npx expo doctor`, or `npx expo install --check`.
- Do not run a release APK/AAB build unless the user requested a build artifact.
- Reuse already passed `o` items from the same app/version checklist when the evidence still matches.
- Update the same app/version report if it already exists.

### `/git`

Synchronizes the current repository with the connected git remote.

Main behavior:

- Inspect current branch, upstream, remote, and changed files.
- Pull with `git pull --rebase --autostash` when local changes exist.
- Commit changes with a user-provided or generated commit message.
- Push with `git push` when upstream exists, or `git push -u origin <branch>` when needed.
- Stop and report when conflicts, missing remotes, risky changes, or force-push situations occur.

Safety:

- Use only when explicitly invoked with `/git` or `$git`.
- Do not run `git reset --hard`, `git clean`, or force push.
- Do not commit generated `.codex/workflow/**/*.md` files.

### `/icon-image`

Creates PNG icon image assets and applies them to the current project instead of using Font Awesome, Lucide, Material Icons, or other icon libraries.

Main behavior:

- Understand the requested icon meaning, target screen, and visual tone.
- Inspect existing asset folders and image import patterns.
- Save PNG assets to a project-appropriate path such as `assets/icons/`, `src/assets/icons/`, or `public/icons/`.
- Apply the PNG using the project's existing image pattern.
- Verify rendered size, blur, cropping, and layout stability.

Safety:

- Use only when explicitly invoked with `/icon-image` or `$icon-image`.
- Do not replace the requested PNG asset with an icon font or SVG icon library.
- Use transparent-background PNG for normal UI icons by default.
- Keep the silhouette readable at small sizes.

### `/dot-image`

Generates expressive modern pixel-art characters, in-world objects, animation sheets, cinematic side-scrolling scenes, layered backgrounds, and icons, then normalizes them with a deterministic Pillow harness. The default theme is `soft-modern-retro`; selectable alternatives are `fantasy`, `sci-fi`, `modern`, `cute`, and `horror`.

Main behavior:

- Save generated source PNG files to `src/assets/raw/`.
- Apply the requested theme, or `soft-modern-retro` when the theme is omitted.
- Apply the reusable `soft-modern-retro` style profile by default, or a project `.codex/context/dot-style.json` override, so independently generated assets retain one palette family and pixel language. The previous `cinematic-sd.json` profile remains selectable for explicit cinematic fantasy work.
- Use deliberate pixel clusters, distinctive silhouettes, selective colored outlines, rich cool shadows, and focused warm highlights.
- Default humanoid characters to readable 2.5-to-3-head SD proportions unless another proportion is requested.
- Apply separate character, object, environment, and icon rules so atmospheric scenery can retain depth without softening gameplay sprites or world props.
- Apply the fixed `char`, `object`, `bg`, `scene`, or `icon` working grid and nearest-neighbor scaling.
- Use a high-density `scene` grid with layered foreground framing, a readable gameplay plane, environmental storytelling, and scene-wide color scripts.
- Default to orthographic 2D projection: side view for characters and environments, front view for icons, with explicit front and top-down overrides.
- Remove connected black isolation backgrounds from character and object assets.
- Limit the palette, remove partial alpha, and verify every enlarged pixel block.
- Split animation sheets into frames, align character and object frames, and apply one shared palette across the sequence to reduce jitter and color flicker.
- Link scene-bound assets to a verified background palette with `--palette-reference`, then build mood previews with the deterministic nearest-neighbor compositor so source designs are not redrawn.
- Emit a clean sprite sheet, individual frame PNGs, and an animation manifest containing layout, timing, playback, and anchor metadata.
- Save verified PNG files and an audit log to `src/assets/clean/`.

Output sizes:

- Character: `64x64` working grid to `256x256` output.
- World object: `64x64` working grid to `256x256` output, with scene-matched palette, lighting, outlines, and a stable bottom-center anchor.
- Background: `128x128` working grid to `512x512` output.
- Cinematic scene: `640x360` working grid to `1280x720` output.
- Icon: `32x32` working grid to `128x128` output.

Use `$dot-image` explicitly or request a pixel-art game asset. `--style-profile auto` uses project `.codex/context/dot-style.json` when present and otherwise the bundled `soft-modern-retro` profile; `none` disables it for explicit experiments. Select a preset with `--theme <soft-modern-retro|fantasy|sci-fi|modern|cute|horror>`; omitting it selects `soft-modern-retro`. Select an orthographic viewpoint with `--view <side|front|top-down>`; omitting it uses the asset default. Use `--scale 1` for native working-grid output. Animation mode is enabled with `--frames <count>` and supports `--columns`, `--animation`, `--fps`, `--anchor`, and `--playback`. Pillow must be available to run the script.

For a shared scene palette, add `--palette-reference <clean-background>.png` when processing a character or object variant. Compose verified assets without generative redesign using `.codex/skills/dot-image/scripts/scene_compositor.py`; layer coordinates and heights use background working-grid pixels and are recorded in a `.composition.json` manifest.

### `/planning`

Creates or updates project planning context for Codex-managed projects.

Primary output:

```text
.codex/context/description.md
```

Update log:

```text
.codex/context/update.md
```

Main behavior:

- Turn a project idea into a practical implementation plan.
- Use `.codex/context/description.md` as the source of truth for project purpose, users, goals, requirements, technical direction, phases, risks, and open questions.
- Update an existing plan in place when requirements change.
- Record what changed in `.codex/context/update.md` when updating an existing plan.
- Routine implementation, bug fixes, copy edits, styling, and behavior-preserving refactors do not activate planning unless requirements change or the user requests a plan edit.
- Reuse available context and read relevant planning sections first; load the full description only when broader context is needed.

### `/reference`

Analyzes a Pinterest URL, image URL, screenshot, moodboard, or visual UI reference and writes project design guidance.

Output:

```text
.codex/context/design-description.md
```

Main behavior:

- Inspect the visual reference with available browser, web, or image tools.
- Extract transferable design traits such as layout rhythm, density, hierarchy, surfaces, component style, typography direction, and interaction feel.
- Describe color direction as adapted mood and role guidance rather than exact values.
- Create or update `.codex/context/design-description.md` so future UI work can follow the reference.

Safety:

- Do not copy exact colors, brand palettes, logos, illustrations, images, unique copy, or proprietary UI details from the reference.
- Ask for a screenshot or direct image attachment when the URL is inaccessible or login-gated.

## Update Flow

Ask Codex to check for a yume-codex update or to check and apply it. The bundled `update-yume-codex` skill checks the upstream commit and project harness before applying updates. In the yume-codex source checkout, it uses a Git fast-forward.

To apply updates manually, run:

```bash
yume-codex update
yume-codex rebase
yume-codex doctor
```

`update` reinstalls the global CLI from GitHub.

`rebase` reapplies `AGENTS.md` and `.codex/` from the installed CLI version while preserving `.codex/context/description.md` when it already exists.

`doctor` verifies required files.

## Version Management

The package version is managed in `package.json`.

Release example:

```bash
npm version patch --no-git-tag-version
```

Then update `CHANGELOG.md`, commit, tag, and push:

```bash
git add .
git commit -m "Release v0.1.12"
git tag v0.1.12
git push origin main --tags
```

Install a specific version by tag:

```bash
npm install -g github:mongchongguri/yume-codex#v0.1.12
yume-codex rebase
```

## GitHub Repository Setup

This package is configured as:

- Package name: `yume-codex`
- CLI command: `yume-codex`
- Repository: `https://github.com/mongchongguri/yume-codex.git`

Add the remote if it is not registered yet:

```bash
git remote add origin https://github.com/mongchongguri/yume-codex.git
```

Push:

```bash
git push -u origin main
```
