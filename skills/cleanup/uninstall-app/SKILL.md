---
name: uninstall-app
description: Remove a Mac app together with its leftover files, using Mole. Use when the user asks to "uninstall Slack", "remove this app completely", "delete an app and its files", "gỡ app", or "xóa ứng dụng".
---

# Uninstall an app

1. If `mo --version` fails, call the Skill tool with "setup-mole" first.
2. Run `mo uninstall --list` and find the app. Use its exact `uninstall_name`.
   If several apps match, ask which one. If none match, say so and stop.
3. Run `mo uninstall --dry-run <uninstall_name>`. It removes nothing.
4. Show the app, the leftover files, and the personal data: what goes and what stays.
5. Ask the user to quit the app, then give them the final command for their own terminal:

   ```bash
   mo uninstall <uninstall_name>
   ```

   Mole asks for confirmation there. Do not try to run it for them.

The app and its files go to the Trash, so they can be restored until the Trash is emptied.
Do not suggest `--permanent`; it skips the Trash.
