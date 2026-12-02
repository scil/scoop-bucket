# Scoop bucket

Personal Scoop bucket. Each app is one manifest in `bucket/<app>.json`.

## Writing a manifest

Before you add or change a manifest, read the shared skill `create-scoop-manifest` (`.claude/skills/create-scoop-manifest/SKILL.md`). It owns the method: probing a release, choosing the package pattern, silent installers, settings persistence and validation.

The skill is a directory junction into the shared `ai-skills` collection, and Git ignores it. After a fresh clone, create it once. Replace `<ai-skills>` with the path of your `ai-skills` clone:

```powershell
cmd /c mklink /J .claude\skills\create-scoop-manifest <ai-skills>\skills\create-scoop-manifest
```

## Conventions

- Indent with 4 spaces. Use LF line endings.
- Order the keys as in this list. Leave out the keys that a manifest does not use.

  ```text
  version, description, homepage, license, architecture,
  extract_dir, pre_install, installer, uninstaller, post_install, pre_uninstall,
  bin, shortcuts, persist, checkver, autoupdate, notes
  ```
- `checkver.ps1 -ForceUpdate` writes CRLF line endings. Convert the file back to LF before you commit.
- Test a manifest before you commit it: `scoop install <absolute path to bucket/<app>.json>`. You do not need to add the bucket first.
- Commit a new app as `feat(bucket): add <app>`. Commit a version bump as `<app>: Update to version X.Y.Z`, which matches the Excavator bot.
- Do not push unless the user asks.
