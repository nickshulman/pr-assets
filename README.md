# pr-assets

Screenshots, walkthroughs and other material linked from pull request descriptions, kept here so they do not
add files to the repositories the pull requests are in.

## Layout

One folder per repository, then one per pull request, named `<PR number>-<short-name>`:

```
<repository>/<PR number>-<short-name>/...
```

- A PR description embeds an image with its raw URL:
  `https://raw.githubusercontent.com/nickshulman/pr-assets/main/<repository>/<folder>/<file>.png`
- It links a document or a folder with its page URL:
  `https://github.com/nickshulman/pr-assets/blob/main/<repository>/<folder>/<file>.md`
- Markdown inside a folder links its own images relatively (`images/s-01.png`), which GitHub renders.

This repository is public so that the images show to anyone reading the pull request. Nothing goes here that
could not be shown in the pull request itself.

## Contents

| Repository | Pull request | Folder |
|---|---|---|
| ProteoWizard/pwiz | [#2766](https://github.com/ProteoWizard/pwiz/pull/2766) Replicate graphs scroll to keep the selected replicate in view | [pwiz/2766-follow-replicate](pwiz/2766-follow-replicate) |
| ProteoWizard/pwiz | [#4726](https://github.com/ProteoWizard/pwiz/pull/4726) AI connector gaps found by walking the tutorials through MCP | [pwiz/4726-mcp-walkthroughs](pwiz/4726-mcp-walkthroughs) |
| ProteoWizard/pwiz | [#4748](https://github.com/ProteoWizard/pwiz/pull/4748) Off-screen rendering fallback for form images | [pwiz/4748-offscreen-rendering](pwiz/4748-offscreen-rendering) |
| ProteoWizard/pwiz | [#4755](https://github.com/ProteoWizard/pwiz/pull/4755) Inno installer: settings import, update check, external tools for all-users installs | [pwiz/4755-installer-settings](pwiz/4755-installer-settings) |
| ProteoWizard/pwiz | [#4823](https://github.com/ProteoWizard/pwiz/pull/4823) Osprey protein-group q-values calibrated against entrapment | [pwiz/4823-protein-fdr](pwiz/4823-protein-fdr) |
| ProteoWizard/pwiz | [#4849](https://github.com/ProteoWizard/pwiz/pull/4849) AlphaPeptDeep library building with CarafeSharp in process, GPU download | [pwiz/4849-alphapeptdeep](pwiz/4849-alphapeptdeep) |
| ProteoWizard/pwiz | [#5078](https://github.com/ProteoWizard/pwiz/pull/5078) SkylineCore.dll split so SkylineCmd runs on Linux: architecture diagrams | [pwiz/5078-skylinecore-split](pwiz/5078-skylinecore-split) |
| ProteoWizard/pwiz | [#5189](https://github.com/ProteoWizard/pwiz/pull/5189) Search tool extraction settings in .blib files: schema, JSON and Full-Scan tab | [pwiz/5189-blib-extraction-parameters](pwiz/5189-blib-extraction-parameters) |
| nickshulman/pwiz | Draft: 21 CFR Part 11 support for the audit log | [pwiz/cfr21-part11-audit-log](pwiz/cfr21-part11-audit-log) |
| nickshulman/targetedms | Draft: 21 CFR Part 11 support for the Skyline audit log | [targetedms/cfr21-part11-audit-log](targetedms/cfr21-part11-audit-log) |
