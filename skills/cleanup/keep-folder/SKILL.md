---
name: keep-folder
description: Protect a folder or cache so Mole never cleans it. Use when the user says "keep this folder", "don't delete this cache", "add it to the whitelist", "giữ thư mục này", or "đừng xóa cái này".
---

# Keep a folder

1. If `mo --version` fails, call the Skill tool with "setup-mole" first.
2. Get the exact path from the user or from the `mo clean --dry-run` list. Never guess it.
3. Check whether `~/.config/mole/whitelist` exists.
   - It does not exist: do not create it, because a new file replaces Mole's default protections.
     Ask the user to run `mo clean --whitelist` in their terminal and press Enter once to save the defaults.
   - It exists: show the line you will add, ask for a yes, then append it. One path per line; `~` works, `..` does not.
4. Run `mo clean --dry-run` again and check that the path is gone from the list.

This protects the path from `mo clean`. It does not stop `mo uninstall` from removing an app's files.
