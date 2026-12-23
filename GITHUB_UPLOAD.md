# Putting v4.0.0-rc2 on GitHub

Repo: https://github.com/shahjalal132/Viral-Faceless-YouTube-Videos-With-Your-Real-Voice

This is the **Viral Faceless YouTube Videos With Your Real Voice** workflow (Faceless Your-Voice Video Producer) v4.0.0-rc2: a release candidate for VideoExpress 4.0, with clips made on a pre-release server and assembled in Videosly. It replaces the earlier community version 0.3.1.

`SYSTEM_PROMPT.md` is the whole workflow: everything below its line is pasted into a chat or onto the community page, and it loads nothing else. Edit that one file to change the workflow.

## (a) The repo: file tree

```
Viral-Faceless-YouTube-Videos-With-Your-Real-Voice/
├── README.md               ← start here
├── SYSTEM_PROMPT.md        ← the whole workflow, one standalone prompt
├── CHATGPT_SETUP.md        ← ChatGPT routes, Full access, connector, Project loader
├── AGENTS.md               ← tells Codex: browser + Videosly connector, run nothing
├── CLAUDE.md               ← tells Claude Code: browser + Videosly connector, run nothing
├── CHANGELOG.md
├── GITHUB_UPLOAD.md        ← this file
├── .gitignore              ← keeps media files out of the repo
├── assets/thumbnail/       ← 1200×630 png to be added
├── docs/
│   ├── community-entry.md  ← paste into the DualUp community page
│   ├── tested-run.md       ← what was tested
│   └── troubleshooting.md  ← how to run it + symptom → fix
├── examples/
│   ├── README.md
│   ├── cold-glass.md
│   └── bread-rises.md
└── skills/faceless-your-voice-video/
    ├── SKILL.md
    └── references/
        ├── videoexpress-dialog.md
        ├── voice-and-id.md
        └── videosly-assembly.md
```

## (b) Upload steps

1. Review the diff against the current `main`.
2. Commit with a message that names the version (`v4.0.0-rc2: ...`) and push to `main`.
3. Test the full prompt (including Videosly) in a fresh chat on production once VideoExpress 4.0 is live.
4. Add the thumbnail and fill the community page from `docs/community-entry.md`.
