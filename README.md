# Mac Skills

[Tiếng Việt](./README.vi.md)

Small skills that let your AI agent clean your Mac. It shows you what will be deleted and asks first.
The cleaning is done by [Mole](https://github.com/tw93/Mole), an open-source tool by tw93.

## Install

Paste this into Claude Code, Codex or Cursor:

```text
Clone https://github.com/tranphuocloc070699/mac-skills and follow the "For AI agents" part of its README.
```

Or run it yourself:

```bash
npx skills add tranphuocloc070699/mac-skills -g
```

In Claude Code you can install it as a plugin instead (pick one, not both):

```text
/plugin install mac-skills --marketplace tranphuocloc070699/mac-skills
```

Then ask: "What is using my disk?" or "Clean my Mac".

## Skills

```text
skills/
├── setup/
│   └── setup-mole       install Mole and check it works
├── inspect/
│   └── disk-usage       see what fills the disk, delete nothing
└── cleanup/
    ├── clean-mac        preview, ask, then free up space
    ├── uninstall-app    remove an app and its leftover files
    └── keep-folder      protect a folder from cleaning
```

## For AI agents

1. Read the five `SKILL.md` files under `skills/`.
2. Ask the user before you install them. After a yes, run this from the cloned folder, with your own agent name
   (`claude-code`, `codex` or `cursor`):

   ```bash
   npx skills add . -g -y --copy --skill '*' -a <agent>
   ```

3. Follow `skills/setup/setup-mole/SKILL.md`.
4. Follow `skills/inspect/disk-usage/SKILL.md` and show the result. Do not clean anything until the user asks.

## Good to know

- macOS only.
- `mo clean` deletes permanently and also empties the Trash. That is why the preview comes first.
- Mole has [its own all-in-one skill](https://github.com/tw93/Mole). This repo splits the work into small ones.

MIT license for these skills. Mole has its own license (GPL-3.0).
