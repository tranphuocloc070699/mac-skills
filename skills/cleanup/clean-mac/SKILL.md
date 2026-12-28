---
name: clean-mac
description: Free up space on a Mac by removing caches, logs and app leftovers with Mole, always with a preview and the user's yes first. Use when the user asks to "clean my Mac", "free up space", "clear the cache", "dọn máy Mac", or "xóa cache".
---

# Clean the Mac

`mo clean` deletes files permanently, and it starts at once with no question when an agent runs it.
So the preview and the question are your job.

1. If `mo --version` fails, call the Skill tool with "setup-mole" first.
2. Run `mo clean --dry-run`. It deletes nothing. The full path list is saved in `~/.config/mole/clean-list.txt`.
   If the preview fails (for example, a sandbox blocks it), stop and say so. A failed preview is not an empty one.
3. Show the user:
   - the total size and the biggest groups
   - what each group is, and what must be downloaded again later
   - that the Trash is emptied too, unless it is protected
   - anything they may want to keep, such as caches of a project they are working on
4. Ask: "Delete these permanently, or keep something first?" Wait for a clear yes.
   "My disk is full" is not a yes.
   To keep something, call the Skill tool with "keep-folder", then go back to step 2.
5. After the yes, run `mo clean`. If your shell is sandboxed, give the user the command to run instead.
6. Run `mo history --json --limit 1` and report what was freed, skipped or failed.

Never run `sudo` or ask for a password. System caches need the user to run `mo clean` in their own terminal.
Never delete a skipped path yourself with `rm`. A skip is Mole's answer.
The real run scans again, so the final size can differ from the preview.
