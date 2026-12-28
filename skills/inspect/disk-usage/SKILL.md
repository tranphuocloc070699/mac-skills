---
name: disk-usage
description: Find which folders and apps use the most space on a Mac, without deleting anything. Use when the user asks "what is using my disk", "why is my Mac full", "which folder is the biggest", "cái gì chiếm dung lượng", or "máy Mac sắp đầy".
---

# Disk usage

Read-only. Nothing is deleted here.

1. If `mo --version` fails, call the Skill tool with "setup-mole" first.
2. Run `mo analyze --json`. Sizes are in bytes.
3. For the 2 or 3 biggest entries, run `mo analyze --json <path>` to look one level deeper.
4. Show at most 7 rows: folder, size, what it probably is. Mark that last column as your guess.
5. Name the next step for each row:
   - `cleanable: true` → the `clean-mac` skill
   - an installed app → the `uninstall-app` skill
   - documents, photos, videos, virtual machines, backups → the user decides; only report the size

`scan_status: partial` means "at least this much"; `unavailable` means unknown, not zero.
Entries can sit inside each other, so never add the sizes together.
Do not promise how much can be freed. Only the preview in `clean-mac` shows that.
