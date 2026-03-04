---
name: fix-rtl
description: Use when Hebrew or Arabic text renders incorrectly in the Claude Code VS Code/Cursor panel, or after a Claude Code extension update resets the RTL fix.
---

# Fix RTL Text in Claude Code Panel

## Overview
Claude Code's webview CSS applies `unicode-bidi: bidi-override` globally, forcing all text LTR and breaking Hebrew/Arabic rendering. This skill fixes it by changing `bidi-override` to `normal`.

## When to Use
- Hebrew/Arabic text appears reversed or garbled in the Claude Code panel
- After updating the Claude Code extension (fix resets on every update)
- User runs `/fix-rtl`

## The Fix

**File location pattern:**
- **Cursor:** `~/.cursor/extensions/anthropic.claude-code-*-win32-x64/webview/index.css`
- **VS Code:** `~/.vscode/extensions/anthropic.claude-code-*/webview/index.css`

**Steps:**

1. Find the extension's `webview/index.css` file:
```bash
find ~/.cursor/extensions/ -path "*/anthropic.claude-code-*/webview/index.css" 2>/dev/null || \
find ~/.vscode/extensions/ -path "*/anthropic.claude-code-*/webview/index.css" 2>/dev/null
```

2. Replace `bidi-override` with `normal`:
```bash
sed -i 's/unicode-bidi:bidi-override/unicode-bidi:normal/g' "<path-to-index.css>"
```

3. Verify the change:
```bash
grep -o '.\{0,40\}unicode-bidi.\{0,40\}' "<path-to-index.css>" | head -3
```

4. Tell the user to **reload/restart** the editor for changes to take effect.

## Important Notes
- This is a **global** fix - applies to all projects in the editor
- Must be **re-applied after every extension update**
- The fix changes `*{direction:ltr;unicode-bidi:bidi-override}` to `*{direction:ltr;unicode-bidi:normal}`
- Other elements already using `unicode-bidi:plaintext` (like file paths) are unaffected
