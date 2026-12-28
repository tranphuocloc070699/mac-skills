---
name: setup-mole
description: Install Mole (the `mo` command) on a Mac and check that it works. Use when the user asks to install or set up Mole, says "cài Mole", or when another skill in this repo needs `mo` and it is missing.
---

# Set up Mole

[Mole](https://github.com/tw93/Mole) is the open-source tool that does the cleaning. These skills only drive it.

1. Run `uname`. If it does not print `Darwin`, say these skills are for macOS only and stop.
2. Run `mo --version`. If it works, report the version and stop. Do not update it unless the user asks.
3. Run `brew --version`.
   - Homebrew is there: ask "Install Mole with `brew install mole`?" and run it after a yes.
   - Homebrew is missing: give the user https://github.com/tw93/Mole#quick-start and stop. Never pipe a download into a shell.
4. Run `mo --version` again and report the version.
5. Tell the user what they can ask next: "what is using my disk?" or "clean my Mac".

Never run `sudo`. Do not clean anything in this skill.
