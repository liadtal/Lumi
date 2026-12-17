# Design: Folder-based skills

**Status:** Draft for review
**Author:** Liad (with Lumi)
**Date:** December 15, 2026

## 1. Summary

Lumi's skill library (`%APPDATA%\Lumi\skills`) becomes a plain folder of skills, handled the same way as every other skill source:

- **Every skill is a folder:** `skills\<name>\SKILL.md`, plus whatever scripts, references and assets it ships with. That is the
  [Agent Skills](https://agentskills.io) layout used by Copilot CLI, Claude Code, Codex and OpenClaw.
- **The files are the source of truth.** No skill data lives in a database. Editing `SKILL.md` in any editor works.
- **The Copilot runtime loads the library** like `~/.copilot/skills`: Lumi adds the folder to the session's skill directories.
  Lumi's own skill provider (`LumiSkillProvider`) is removed.
- **Skills keep their GUID id.** Chats, Lumis and the mobile app keep linking skills by id, exactly as before. A library skill stores its
  id in its own frontmatter. External skills keep no id, as today: chats track them by name, and Lumis link library skills only.
- **Lumi-only details** (id, display name, icon, built-in flag) move into the skill's own frontmatter.

On first start, a one-time migration turns each existing skill into a folder that keeps its id, so every chat and Lumi link keeps working
unchanged. It leaves the old data in place, so an older Lumi version keeps working.

## 2. Problem

| Today | Effect |
|---|---|
| A skill's text lives in `data.json` (`AppData.Skills`). `skills\*.md` is a write-only mirror that `SyncSkillFiles` rewrites for **every** skill on **any** skill save. | Editing a skill file by hand is silently lost the next time any skill is saved. |
| **Import** of a skill folder reads only `SKILL.md`, and warns that the companion files "can't be carried". The drop area says "Drop a file here" and the picker is file-only. | Imported skills that rely on scripts or references are broken, and folder import is undiscoverable. |
| **Make a copy** of a plugin or Copilot-folder skill copies its files into `skills\.files\<id>\` and appends a "Supporting files are in `<absolute path>`" footer. | Import and Make a copy store skills differently. The footer bakes in an absolute path. |
| **Share**, **Send to** and **Save to folder** write only `SKILL.md`. | Exported skills lose their files. |
| Library skills reach the runtime through `LumiSkillProvider`, which serves Markdown "without a filesystem identity" and rebuilds the frontmatter from `name` and `description` only. | The runtime never gets a folder for a library skill. Frontmatter keys such as `allowed-tools` are dropped. |

## 3. Goals and non-goals

**Goals**
- One storage format for every way a skill enters Lumi: create, import, make a copy, `manage_skills`, and built-in seeding.
- Skills ship and use supporting files exactly as they do in other tools.
- Hand edits to `SKILL.md` take effect, with no import step.
- One mechanism for all skill sources: the runtime loads them all from folders.
- Every library skill keeps a stable id that Lumi links it by, whatever its folder or display name.
- Existing skills, chats and Lumis keep working after the upgrade without rewriting any link, and an older Lumi still works after a
  downgrade.

**Non-goals**
- Moving the files in old "Make a copy" bundles (`skills\.files\<id>\`). Their footers keep working (§5.9).
- Installing from Git or ClawHub, auto-update, version pinning. Possible follow-ups (§10).
- Changing how preloaded skills are presented to the model (§5.6, §9).
- Letting Lumis link external skills. Lumis link library skills only, as today (§10).

## 4. Background: how the runtime loads folder skills

From the Copilot SDK docs (`docs/features/skills.md`):

- **Discovery.** `SessionSkillOptions.Directories` lists parent folders. The runtime searches each one recursively for the topmost `SKILL.md`
  on each path. Folders whose names start with `.` are skipped, so `.files`, `.backups` and `.legacy` are ignored. Loose `Name.md` files are
  **not** skills.
- **Identity.** The frontmatter `name` is the runtime's identifier for a skill; if it's missing, the folder name is used. A `SKILL.md`
  without a `---` frontmatter block is skipped. Lumi maps its own ids to these names (§5.3).
- **Catalog vs body.** The model always sees each skill's name and description. The body is read only when the skill is activated.
- **Supporting files.** On activation the model sees `Base directory for this skill: <absolute path>`, then a list of the folder's other
  files, then the instructions (exact format in §5.6). Sandboxed processes get read-only access to skill folders.
- **No automatic refresh.** Directories are scanned when skills first load. After adding, editing or removing skills, the session must call
  `session.Rpc.Skills.ReloadAsync()`.
- **Sub-agent preloading.** A custom agent's `Skills` list is resolved by name from the session's `skills.directories`, and those skills
  are injected into the agent's context at startup.

The activation format was captured by loading a real folder skill (`excalidraw`) with the bundled CLI 1.0.124; §5.6 copies it.

### Skill sources

| Source | Where | How it reaches a session | After this change |
|---|---|---|---|
| **Lumi library** | `%APPDATA%\Lumi\skills` | `LumiSkillProvider` (content from `data.json`) | **`SessionSkillOptions.Directories`**, like the rows below |
| Copilot personal skills | `~/.copilot/skills`, `~/.agents/skills` | Runtime discovery paths, passed in `SessionSkillOptions.Directories` | Unchanged |
| Personal skill folders (Settings → Skill folders) | `~/.claude/skills`, `~/.codex/skills`, `~/.cursor/skills`, opencode; user-editable | `SessionSkillOptions.Directories` | Unchanged |
| Project skills | The working directory and a project's additional context folders | Runtime discovery paths for the `project` scope | Unchanged |
| Plugin skills | Installed Copilot plugins | `SessionPluginOptions.Directories` | Unchanged |
| Runtime built-in skills | Inside the runtime | The runtime itself | Unchanged |

What still sets the library apart is only what Lumi offers on top: editing in Lumi, icons, display names, built-ins, and deletion.
External sources stay read-only in Lumi (Open, Open folder, Make a copy).

### Who reads a skill, and when

| Path | Trigger | Who reads it | Today (library) | After |
|---|---|---|---|---|
| **Catalog** | Session setup, `ReloadAsync` | Runtime | `LumiSkillProvider.ListSkillsAsync` from `data.json` | Runtime scans the folder (frontmatter only) |
| **On demand** | Model invokes the `skill` tool | Runtime | `LumiSkillProvider.ReadSkillAsync` from `data.json` | Runtime reads `SKILL.md` |
| **Sub-agent Lumis** | Session setup | Runtime | Provider, by runtime name | Runtime, by name from the directories (Lumi maps ids to names) |
| **Preloaded** | Skills linked to the active Lumi, and library chips in the chat | Lumi, in `SystemPromptBuilder` | `Skill.Content` from `data.json` | `SKILL.md`, read when the system prompt is built |

## 5. Design

### 5.1 Storage layout

```
%APPDATA%\Lumi\skills\
  build-and-release\            ← a skill (folder name = frontmatter name)
    SKILL.md
    scripts\deploy.ps1
    references\ev2.md
  code-helper\
    SKILL.md
  .migration.json               ← written by the migration (§5.9)
  .legacy\                      ← old single-file mirrors, moved aside by the migration
  .files\<id>\                  ← old "Make a copy" bundles, unchanged
  .backups\                     ← unchanged: rolling content backups
```

### 5.2 Frontmatter

```markdown
---
name: build-and-release
description: Run and track end-to-end build and release via Azure DevOps and EV2.
metadata:
  lumi-name: "Build and Release"
  lumi-icon: "🚀"
  lumi-builtin: "true"
  lumi-id: "3f2a6c1e-…"
---
<instructions>
```

| Key | Meaning | Required |
|---|---|---|
| `name` | The runtime's name for the skill. Lowercase letters, digits and `-`, at most 64 characters, and the same as the folder name (Agent Skills rules). | Yes |
| `description` | Shown to the model in the catalog. | Yes |
| `metadata.lumi-name` | Display name in Lumi. Defaults to `name`. `CapabilityPackWriter` already writes this key when sharing. | No |
| `metadata.lumi-icon` | Icon in Lumi. Defaults to ⚡. | No |
| `metadata.lumi-builtin` | Marks a Lumi built-in (localized description, built-in migrations). | No |
| `metadata.lumi-id` | The skill's identity, a GUID. Written by the migration (the skill's `data.json` id) or when the skill is created; derived from the folder name when missing (§5.3). | No |

Other frontmatter keys (`allowed-tools`, `license`, …) are kept untouched by every Lumi write.

### 5.3 Identity and links

- **Every skill has a GUID `Id`.** Links use it exactly as before folders:
  - `Chat.ActiveSkillIds` (`List<Guid>`) holds a chat's library chips. `Chat.ActiveExternalSkillNames` still holds its external chips,
    which keep slash-command activation (§9, decision 5).
  - `LumiAgent.SkillIds` (`List<Guid>`) holds a Lumi's linked library skills.
  - The mobile protocol's `RemoteSkill.Id`.

  No link field changes, so the migration never touches chats or Lumis (§5.9).
- **A library skill keeps its id in its frontmatter**, as `metadata.lumi-id`:
  - The migration writes each skill's existing `data.json` GUID, so every existing chat and Lumi link keeps working.
  - A new skill (create, Make a copy, `manage_skills`, built-in seeding) gets a fresh random GUID.
  - An imported skill gets a new GUID. Import never overwrites a library skill: a skill identical to one in the library links to it
    instead, and any other is added next to it under a unique name.
- **Renaming** a skill in Lumi changes only `metadata.lumi-name`. The folder name and the id stay, so links never break (§9, decision 4).
- **A library folder without `lumi-id`** (made by hand, copied in, written by another tool) gets an id derived from its folder name: a
  name-based GUID in the style of UUIDv5, a SHA-1 hash of a fixed Lumi-library namespace GUID and the lower-cased folder name. The same
  folder gets the same id on every scan and every machine.
  - Scanning the library never writes to a skill folder.
  - Lumi writes the derived id into `SKILL.md` only when it saves that skill anyway (edit, rename, icon change). The value is the same
    before and after, so links made earlier stay valid.
- **Two library folders with the same `lumi-id`** (for example, a folder copied by hand): the first by folder name (ordinal,
  case-insensitive) keeps the id. The other uses its name-derived id, and the Skills page shows a warning on it. Nothing is rewritten
  automatically; saving that skill writes its derived id, which resolves the clash for good.
- **External skills** (plugins, the Copilot skills folder, project skills) are never written by Lumi and have no id, as today. Chats track
  their chips by name (`Chat.ActiveExternalSkillNames`).
- **The runtime knows skills by folder name.** When building a session, Lumi maps a Lumi's ids to folder names for sub-agents (§5.5),
  and reads preloaded skills by id (§5.6).
- A Lumi's link whose id no longer resolves (for example, the folder was deleted) is shown as **missing** and skipped. It is not deleted,
  so restoring the folder restores the link. A chat chip that resolves nowhere once discovery finishes is dropped, as today.
- Messages are unchanged: each message already stores the skills it used by name (`ChatMessage.ActiveSkills`, `SkillReference`).

### 5.4 `SkillLibrary`: the one component that writes library files

A new service that owns all library file I/O. It holds no persistent state; everything comes from disk.

| Member | Purpose |
|---|---|
| `List()` | Scans `skills\*\SKILL.md` and returns one entry per skill: id (§5.3), name, display name, description, icon, built-in flag, folder, state (`Ok` or `Invalid`), and whether its `lumi-id` duplicates another folder's. Reads only the frontmatter and never writes. Cached per file, keyed by last-write time and size, so a rescan costs one metadata lookup per skill. |
| `Find(name)`, `FindById(id)` | One entry from the cache. |
| `ReadInstructions(name)` | The body, read from disk on every call. Not cached. |
| `ReadSkillFile(name)` | The full `SKILL.md`, for the editor and export. |
| `Create(draft, reservedNames?, sourceFolder?, sourceSkillFile?)` | Picks a unique name (below) and gives the skill its id (the draft's id when it is free, such as the migration's old id; otherwise a new GUID), builds the folder in a `.staging-*` folder (copying `sourceFolder` when given), then moves it into place. The single entry point for create, import, make a copy, `manage_skills`, built-in seeding and migration. |
| `Save(name, draft)`, `SaveInstructions(name, body)`, `SaveSkillFile(skill, text)` | Back up the prior text to `skills\.backups` (10 per skill), then write atomically. `Save` patches only the keys Lumi owns, so other frontmatter keys survive. Every save writes the skill's id into `lumi-id` if it was missing (§5.3). |
| `AddFiles(name, paths)` | Copies files into the skill's folder. |
| `Delete(name)` | Moves the folder to `skills\.deleted` (kept 30 days). |
| `TryCollectFolder(folder)` | Validates a folder for import: at most 200 files and 10 MB, no symlinks or junctions, hidden entries skipped. |
| `event Changed` | Raised after every write; open sessions reload their catalog (§5.5). |

All of Lumi's bookkeeping folders (`.staging-*`, `.deleted`, `.legacy`, `.backups`) and `.migration.json` live under `skills\`. The runtime
skips dot folders, and `.migration.json` has no `SKILL.md`.

**Unique names.** `Create` slugifies the display name (lowercase letters, digits and hyphens, at most 64 characters). If the name is
already used by a library skill or by a reserved name the caller passes, it appends `-2`, `-3` and so on. Today only Make a copy passes
the external skill names it knows about; creating, importing, `manage_skills`, migration and seeding check library names only, so a library
skill can share a name with an external one. Nothing flags that yet (decision 9).

### 5.5 Session wiring

- **Add the library root to the session's skill directories** in `ChatViewModel`, where the session's skill roots are assembled (and in
  `ChatViewModel.Sandbox.cs`). It is not added to the capability provider's discovery roots, so the library is never listed as an
  external source. `SessionConfigBuilder.ApplySessionSkillRoots` passes the folders on.
- **Remove `LumiSkillProvider`** and `ChatViewModel.BuildLumiSkillProvider`. A chat session is also built with discovery off when the
  capability catalog is unresolved; the provider kept library skills available then, so `SessionConfigBuilder.Populate` now enables skills
  and passes the skill folders whenever there are any (folders start nothing, unlike MCP servers). The read-only resume passes none.
- **Sub-agent Lumis.** `BuildCustomAgents` maps `LumiAgent.SkillIds` to library folder names and sets `CustomAgentConfig.Skills` to
  them. The runtime resolves the names from the directories; today Lumi maps ids to provider names.
- **Lumis with tool restrictions.** Today, when the active Lumi's tool list excludes `skill`, Lumi registers no provider and gives
  sub-agents no library skills (`LumiSkillProvider.IsAllowedForAgent`). The same check moves to the call that adds the library root, so that
  behavior is unchanged.
- **Reload after edits.** `SkillLibrary.Changed` makes every open chat call `Rpc.Skills.ReloadAsync()` on its live session and rebuild
  preloaded text on the next send. Hand edits made outside Lumi are picked up by the next session or the next Skills-page refresh; a
  `FileSystemWatcher` is a follow-up (§10).
- **Collisions.** `LumiSkillProvider` renamed a Lumi skill that shared a name with an external one, so the runtime never saw two. The
  library is now a plain skill directory, so a library skill and an external skill of the same name both reach the runtime, which decides
  which one wins; the SDK docs don't say for two file-based skills (§8). Lumi's own catalog still prefers the library skill. Whether to
  prevent or flag this is decision 9.

### 5.6 Preloaded skills: `SystemPromptBuilder`

Preloaded skills stay in the system prompt, as today (§9, decision 2). What changes is where the text comes from and which skills qualify.

- **Source:** `SKILL.md` on disk, looked up by id through `SkillLibrary`.
- **Which skills:** the active Lumi's `SkillIds` and the chat's library chips (`ActiveSkillIds`).
  External chips keep today's behavior: they're activated each turn through the slash command, not preloaded (§9, decision 5).
- **Format:** the runtime's activation format, so the model sees a preloaded skill the same way it sees an activated one:

```
### Build and Release
Base directory for this skill: C:\Users\…\AppData\Roaming\Lumi\skills\build-and-release

Additional skill files available if needed (use as directed by SKILL.md):
  - C:\Users\…\AppData\Roaming\Lumi\skills\build-and-release\scripts\deploy.ps1

<instructions, unchanged>
```

- This was captured from the runtime (CLI 1.0.124) activating a folder skill. The file list uses absolute paths, is omitted when the
  folder holds only `SKILL.md`, and Lumi caps it at 100 entries.
- Because the path lives in the system prompt, it survives compaction. A skill the model loads on demand loses it.

### 5.7 Sandbox

Skill folders passed in `Directories` already get read-only sandbox access from the runtime, and `SandboxReadOnlyRoots`
(`ChatViewModel.Sandbox.cs`) already covers the session's skill roots. One addition: when a Lumi with tool restrictions preloads a skill but
the library root isn't added (§5.5), `SandboxReadOnlyRoots` adds that skill's own folder, never the whole library.

### 5.8 Built-in skills

- Built-ins are ordinary library folders with `metadata.lumi-builtin: "true"`. Seeding writes them through `SkillLibrary.Create`.
  Today's rules for when a built-in is seeded are kept.
- The localized description still comes from `Loc.GetBuiltInDescription`, keyed by the skill's name.
- Built-in text migrations (`MigratePlatformSpecificBuiltInSkills`, `MigrateCodeReviewerIndependence`, `RemoveRetiredCodingHelpers`, and
  future ones) keep their rule of patching only when the expected original text is present, so user edits are respected. They read and
  write `SKILL.md` through `SkillLibrary` instead of `Skill.Content`.

### 5.9 Migration

Because skills keep their ids (§5.3), the migration only moves skills into folders. Chats, Lumis, the chat database and the mobile
protocol are not touched.

**When:** at startup, in the `DataStore` constructor, like the existing one-time migrations. It runs before anything reads skills, and
before built-in seeding.

**It is driven by a record, not a flag.** `skills\.migration.json` maps each old skill id to its folder name. It lives in the skills folder,
so an older Lumi can't drop it the way it would drop an unknown setting from `data.json`. Lumi reads the map only during migration.

```mermaid
flowchart TD
    A[Startup] --> B{Skill in data.json<br/>not in .migration.json?}
    B -->|yes| C[Create its folder with lumi-id = its old id,<br/>add id → folder name to the map]
    C --> B
    B -->|no| D[Move old mirror files<br/>into .legacy]
    D --> E[Done]
```

**Step 0: legacy text migrations.** The built-in text migrations that already existed (platform-specific text, retired helpers, Code Reviewer
independence) run first, on the `data.json` skills not yet in the map, so every skill reaches its folder with today's text.

**Step 1: skills** (each `data.json` skill whose id isn't in the map yet):
1. Before the first change, copy `data.json` to `data.json.pre-skill-folders.bak`, once.
2. Pick a unique name (§5.4).
3. **Body:** if the old mirror `skills\<SanitizeFileName(Name)>.md` maps to exactly one skill and its text differs from `data.json`, the
   file wins and the `data.json` text is saved to `.backups`. Otherwise the text comes from `data.json`.
4. Write `skills\<name>\SKILL.md` with `name`, `description`, `lumi-name`, `lumi-icon`, `lumi-builtin` (built-ins become folders marked
   `"true"`) and `lumi-id` (the skill's old GUID).
5. Set the folder's creation time to the skill's `CreatedAt`, so sorting by date is unchanged.
6. Add `id → folder name` to `.migration.json`, written after each skill so an interrupted run resumes.

Then move the old mirror files (`skills\*.md`) into `skills\.legacy\`. `SyncSkillFiles` is removed.

**Not touched:** the `Skills` list in `data.json`, chats and the chat database, Lumis' `SkillIds`, and `.files\<id>\` bundles. Every link
already holds the id its skill's folder now carries, so no link needs rewriting. Old "Make a copy" skills keep their absolute-path footer,
which still points at `.files\<id>\`, so they keep working.

**Failure:** an error (a corrupt `.migration.json`, access denied) is logged and doesn't stop Lumi from starting. The migration runs again
at the next start.

**Running again is safe:** a skill already in the map is skipped, so it isn't duplicated, and deleting a skill in the new version doesn't
bring it back.

**Downgrade and return:**
- `data.json` keeps its old `skills` list untouched, and chats and Lumis still hold the same GUIDs, so an older Lumi works exactly as it
  did before the upgrade. Its `SyncSkillFiles` rewrites only loose top-level `<name>.md` files and never touches the skill folders.
- What a downgrade loses: skills created, and edits made, in the new version. They live only in the folders.
- Back on the new version:
  - Skills already in `.migration.json` aren't migrated again, so they aren't duplicated.
  - Skills created in the older version aren't in the map, so step 1 migrates them then.
  - Edits made in the older version to skills that were already migrated are **not** picked up: they exist only in `data.json` (§7).
- Share codes in the new format (`lumi2.`) can't be imported by an older Lumi.
## 6. Changes by area

### 6.1 Phase 1: core

| Area | Files | Change |
|---|---|---|
| Model | `Models\Models.cs` | `Skill` is now the runtime-only library record returned by `SkillLibrary.List()`, and keeps its `Guid Id` (from `metadata.lumi-id`, or derived, §5.3). The old database type becomes `LegacySkill`, kept in `AppData.LegacySkills` (JSON name `skills`) for migration and downgrade. `LumiAgent.SkillIds`, `Chat.ActiveSkillIds` and `Chat.ActiveExternalSkillNames` are unchanged. |
| Library | **new** `Services\SkillLibrary.cs` | §5.4. |
| Migration | `Services\DataStore.cs` | §5.9. Remove `SyncSkillFiles`, `GetSkillFilePath`, `SkillFileNameConflicts` and `SyncSkillFilesForIds(Async)`. Built-in seeding and text migrations go through `SkillLibrary`. |
| Session | `ChatViewModel.cs`, `ChatViewModel.Tools.cs` (`BuildCustomAgents`), `Services\SessionConfigBuilder.cs` | Add the library root to the session skill directories (§5.5). Sub-agent `Skills`: the Lumi's ids mapped to folder names. Reload live sessions on `SkillLibrary.Changed`. `SessionConfigBuilder` loses its skill-provider parameter, and passes skill directories even when external discovery is off. |
| Provider | `Services\LumiSkillProvider.cs`, `ChatViewModel.Tools.cs` (`BuildLumiSkillProvider`) | Delete. Move `IsAllowedForAgent` to where the library root is added. |
| Preload | `Services\SystemPromptBuilder.cs` (L626–668) | §5.6. |
| Sandbox | `ViewModels\ChatViewModel.Sandbox.cs` | §5.7. |
| Chips and links | `ChatViewModel.Context.cs`, `ChatViewModel.Tools.cs` (`RefreshActiveSkillChipsFromState`, external chip filtering), `ChatViewModel.cs` (`BuildSkillReferences`, `ResolveSkillMarkdown`, chat load/save), `ChatViewModel.Steering.cs`, `ChatViewModel.ChatStateCleanup.cs`, `ChatViewModel.Debug.cs` | Links and chip state are unchanged: library chips by id, external chips by name. Library ids resolve through `SkillLibrary` instead of `AppData.Skills`, external ones through the capability snapshot. |
| Other id users | `ChatHistoryService` (`DescribeActiveSkills`), `ChatForkFactory`, `AppDataSnapshotFactory`, `ChatOrchestrationService`, `Remote\RemoteProjector`, `LumiDebugBridge`, `LumiFeatureManager` (skill delete), `SkillsViewModel` (usage count) | Unchanged ids. Where they read a skill's details, they resolve the id through `SkillLibrary`. |
| Remote protocol | `Lumi.Remote.Protocol\RemoteLibraryDtos.cs`, `LumiRemoteServer`, mobile app | Unchanged: `RemoteSkill` keeps its Guid `Id`. `LumiRemoteServer` resolves it through `SkillLibrary`. |
| Content readers | `SkillsViewModel` (editor), `TranscriptBuilder`, `GlobalSearchService`, `LumiCapabilityProvider`, `LumiDebugBridge`, `LumiRemoteServer`, `CapabilityPackWriter`, `CapabilityImporter`, `MainViewModel` | Replace `skill.Content` with `SkillLibrary.ReadInstructions`. |
| Make a copy | `Services\Capabilities\ExternalCapabilityCopier.cs` | Copy the source folder as-is into `skills\<name>\`, keeping its `SKILL.md`; add only `lumi-*` metadata. No `.files\<id>`, no footer. |
| Import | `ViewModels\ImportSheetViewModel.cs`, `Services\Sharing\SkillArchive.cs` (new), `CapabilityPackReader.cs`, `CapabilityImporter.cs` | A folder, a `.zip` or a `lumi2.` code is validated (limits in §5.4 and §6.2; no symlinks, junctions or escaping paths; `.git`, `__MACOSX` and hidden entries skipped), previewed, then created through `SkillLibrary.Create`. Executable or script files raise the existing `ImportRisk.RunsOnThisComputer`, and the preview lists the files. The "Only the instructions are imported" warning is removed. A single `.md`, a `lumi1.` code or a text pack creates a folder holding only `SKILL.md`. |
| Import UI | `Views\ImportSheetView.axaml(.cs)`, `Resources\Strings\*.json` (11 languages) | "Drop a file or skill folder here", and add "skill folder or .zip" to the accepted formats. Add **Choose folder…**. Replace the companion-files warning with an "Includes N files" fact. |
| `manage_skills` | `Services\LumiFeatureManager.cs` | Create, update and delete go through `SkillLibrary`. Results include the skill's folder, so the agent can add scripts with its file tools. The `import` action becomes a no-op that reports "skills are read from disk", kept for compatibility. |
| Skills page | `SkillsViewModel`, `SkillsView` | Lists `SkillLibrary.List()`. Flags `Invalid` skills (with the parse error) and folders whose `lumi-id` duplicates another's (§5.3). |
| Lumi editor | Lumi editor view model and view | Unchanged: the skill picker lists library skills, and selections are stored by id in `SkillIds`. |
| Docs | `docs\user-guide.md` (~L697–713) | Skill folders, folder import, editing `SKILL.md` directly, and ids surviving renames and hand-made copies. |

### 6.2 Phase 2: experience

| Area | Change |
|---|---|
| Editor | A **Files** section: list, **Open folder**, **Add files** (`SkillLibrary.AddFiles`). If `SKILL.md` changed on disk since the editor loaded it (last-write time or size), offer **Reload** or **Overwrite** on save. |
| Share / export (D7) | A skill with only `SKILL.md` keeps today's formats (`.md`, `lumi1.` code, text pack). A skill with files is shared whole: **Save as file** writes `<name>.zip`; **Save to folder** and **Send to** (Claude Code, Codex, Gemini, Cursor) copy the folder; **Share code** produces a `lumi2.` code; a pack that includes such a skill is saved as `.zip`. *Copy for chat* stays text-only. |
| `lumi2.` code | base64url of a 4-byte SHA-256 prefix followed by the Brotli-compressed bundle. The bundle is a version byte, a file count, then each file's relative path and bytes; the first file is the document. Decoding is capped at 16 MB and rejects non-canonical paths. An older Lumi reports the code as coming from a newer version. |
| Zip import | Accept `.zip`: at most 800 entries and 40 MB, each skill within the folder limits; zip-slip paths and symlinks are rejected. |

### 6.3 Unchanged

- External skill sources and how they're discovered.
- How chats, Lumis and the mobile app link skills: by GUID id, in the same fields and on the same wire format.
- Messages and transcripts (they already store skills by name).
- How preloaded skills appear to the model, apart from the runtime-format header for skills with a folder.
- The external-chip slash-command activation.

## 7. Risks

| Risk | Mitigation |
|---|---|
| **Downgrade.** Skills created, and edits made, in the new version aren't seen by an older version; edits made in an older version to skills that were already migrated aren't picked up on return. | `data.json`'s `skills` list is left intact and links still hold the same GUIDs, so the older version works as before. These edits are the only loss; document it. |
| **Duplicate `lumi-id`** from a skill folder copied by hand. | The first folder by name keeps the id; the copy uses its name-derived id and shows a warning on the Skills page. Saving the copy writes that id, which ends the clash. Nothing is rewritten automatically. |
| **A hand-made folder's id depends on its folder name.** Renaming such a folder on disk before Lumi has saved it changes its id, so its links show as missing. | Lumi writes the id into `SKILL.md` on the first save (edit, rename, icon change); after that, its id no longer depends on the folder name. Skills Lumi created or migrated carry their id from the start. |
| **Name collisions** between a library skill and an external one; the runtime's precedence isn't documented. | Only Make a copy avoids them today (§5.4). Open: decision 9. Verify precedence (§8). |
| **Catalog text changes slightly.** The provider described a skill as "Display Name: description"; the runtime shows the frontmatter `description` only. | The model still sees the same name and description. Low risk; check during evaluation. |
| A hand edit breaks the frontmatter. | The runtime skips that skill. The Skills page shows it as `Invalid` with the parse error. |
| Hand edits during a session aren't seen until a reload. | Edits made in Lumi trigger `ReloadAsync`. A `FileSystemWatcher` for hand edits is a follow-up (§10). |
| Imported scripts are untrusted code. | Nothing runs on import. The preview shows the risk level and file list. Skill folders are read-only to the sandbox. Content scanning is a follow-up (§10). |
| Synchronous file reads on the UI thread (Skills page, search). | Frontmatter is cached and refreshed with metadata-only checks. Body reads happen off the UI thread where practical. |
| The runtime's related-files format changes in a later runtime. | The preload copy (§5.6) is pinned by a test against a captured activation. A runtime bump that changes it fails that test. |

## 8. Testing

Add tests to the existing test project, focused on new behavior.

**Migration**
- A `data.json` skill becomes `skills\<name>\SKILL.md` with the expected frontmatter, its `lumi-id` is its old GUID, and the map records it.
- A hand-edited mirror wins, and the `data.json` text is backed up.
- Name clashes get `-2`.
- Chat and Lumi links are left as they were and still resolve to the same skills. The chat database isn't written.
- `data.json`'s `skills` list is unchanged, so an older version still reads it.
- Running again is a no-op. A skill deleted after migration isn't recreated.
- Downgrade and return: a new skill in `data.json` is migrated, and an already migrated one isn't duplicated.

**SkillLibrary**
- Create makes a unique name and a new id, and keeps a requested id unless another skill has it.
- Save keeps unknown frontmatter keys and makes a backup.
- A folder without `lumi-id` gets the same derived id on every scan, scanning doesn't write to it, and the first save writes that same id
  into `SKILL.md`.
- Two folders with the same `lumi-id`: the first by folder name keeps it, the other gets its derived id and is flagged; saving it ends the
  clash.
- A folder without an id gets the same derived id on every scan; two folders with one id keep it for the first by folder name only.
- The frontmatter cache refreshes when last-write time or size changes.
- Bad frontmatter yields `Invalid`.

**Session**
- The library root is in `Directories`, except for a Lumi whose tools exclude `skill`.
- Sub-agent `Skills` holds the folder names of the Lumi's linked ids.
- A library write triggers `ReloadAsync`.

**SystemPromptBuilder**
- A preloaded skill gets the base-directory line and the file list, in the format captured from the runtime (§5.6).
- A library skill linked to a Lumi is preloaded, in the main session and in the Lumi's sub-agent.

**Import and Make a copy**
- A folder with scripts is copied whole and raises `RunsOnThisComputer`.
- Symlinks and escaping paths are rejected; limits are enforced.
- Make a copy copies the source folder as-is, with no footer.

**Manual**
- Import a skill folder that ships a script, and have a chat run the script with the sandbox on.
- Edit `SKILL.md` in Notepad, start a new chat, and confirm the edit is used.
- Rename a skill in Lumi and confirm the Lumis and chats that use it keep it. Copy a skill folder in Explorer and confirm the copy shows the
  duplicate-id warning until it's saved.
- Upgrade a copy of a real profile, then open an old chat: its message chips render and its active chips are kept.
- Downgrade to the previous version and confirm skills, chat chips and Lumi links still work.
- Create a library skill with the same name as a `~/.copilot/skills` skill and record which one the runtime uses.

## 9. Decisions

| # | Decision | Recommendation | Status |
|---|---|---|---|
| 1 | Source of truth: database or disk? | Disk. No skill data in a database; Lumi-only details go in frontmatter. | **Decided** |
| 2 | Preloaded skills: keep them in the system prompt, or have the model load them with the `skill` tool? | Keep them in the system prompt. On-demand loading risks the model not loading the skill, gives the instructions the lower authority of a tool result, loses the folder path after compaction, and adds a tool call. Worth an A/B eval, not a default change. | **Decided** |
| 3 | Identity: ids or names? | Keep GUID ids. A library skill stores its id in `metadata.lumi-id` (the migration writes its `data.json` id; a new or imported skill gets a fresh one). A folder without one gets an id derived from its folder name. External skills keep no id, as today. Chats, Lumis and the mobile protocol keep linking by id, so no link is migrated and a downgrade keeps working. Lumi maps ids to folder names for the runtime. | **Decided** |
| 4 | Does renaming a skill in Lumi change its name (folder and links) or only its display name? | Only the display name (`metadata.lumi-name`). The folder and the id stay, so links never break. | **Decided** |
| 5 | Should external skill chips be preloaded like library chips? | Not now. Keep the slash command for external chips, so their behavior doesn't change. Revisit after the switch. | **Decided** |
| 6 | Built-ins: seeded into the user's library (editable), or shipped read-only with the app? | Seed them into the library as ordinary folders marked `lumi-builtin: "true"`, so users can edit them and the built-in migrations still apply. | **Decided** |
| 7 | Lumi packs and codes for skills with files: text-only, or carry the files? | Carry the whole folder: `.zip` for files and packs, a folder copy for Save to folder and Send to, and a new `lumi2.` code (§6.2). Skills without files keep today's formats. | **Decided** |
| 8 | Move old `.files\<id>\` bundles into the skill folder and drop the footer? | Not in the migration. They keep working. Possibly a later, user-initiated cleanup. | **Decided** |
| 9 | Library and external skills with the same name: prevent, flag, or leave to the runtime? | Pass the known external names as reserved names on every create path, and flag existing collisions on the Skills page. Optionally pin the runtime's precedence with an integration test. | **Open** |

## 10. Follow-ups (out of scope)

- Install a skill from a Git URL (`owner/repo@ref`) with update checks, as OpenClaw does.
- A `FileSystemWatcher` on the library root, so hand edits refresh the Skills page and live sessions immediately.
- Static content scan on import (secrets, suspicious commands), shown in the preview.
- Optional cleanup that moves old `.files\<id>\` bundles into their skill folders.
- Let Lumis link external skills (plugins, the Copilot skills folder), by name.
- After a few releases, remove `data.json`'s old `skills` list (`AppData.LegacySkills`) and the migration code.

## 11. References

- Copilot SDK: `docs/features/skills.md`, sections *Skill directories*, *Supporting files (experimental)*, reloading skills, and custom
  agents' `skills`.
- Agent Skills specification: <https://agentskills.io>.
- OpenClaw skills docs (folder as source of truth, file watcher, `name` as identity).
