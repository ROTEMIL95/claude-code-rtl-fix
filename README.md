# Claude Code RTL Fix

Fix for Hebrew and Arabic (RTL) text rendering in the Claude Code VS Code / Cursor extension.

## The Problem

Claude Code's webview CSS applies a global rule that forces all text to render left-to-right:

```css
* { direction: ltr; unicode-bidi: bidi-override; }
```

This breaks Hebrew, Arabic, and any other RTL language — text appears reversed and unreadable.

Before : 

<img width="687" height="513" alt="before" src="https://github.com/user-attachments/assets/3f473ae3-bcd8-41f2-8728-26a820d25b4b" />

After : 

<img width="638" height="324" alt="after" src="https://github.com/user-attachments/assets/c0b3e751-c5f2-4052-be7a-fde053552692" />


## The Fix

Change `bidi-override` to `normal`:

```css
* { direction: ltr; unicode-bidi: normal; }
```

This keeps the default layout direction as LTR (appropriate for code) while allowing the browser's native BiDi algorithm to handle RTL characters correctly.

---

## Three Ways to Fix

### 1. Easiest — Ask Claude Code

Type in the Claude Code chat:

```
please change unicode-bidi:bidi-override to normal in the webview CSS
```

Claude will find the file and fix it automatically.

### 2. With a Skill — `/fix-rtl`

Install the skill from the [`skill/`](skill/) directory, then just type `/fix-rtl` in the Claude Code chat.

### 3. Manual Fix

1. Navigate to your IDE's extensions directory:
   - **Cursor:** `~/.cursor/extensions/anthropic.claude-code-*/webview/index.css`
   - **VS Code:** `~/.vscode/extensions/anthropic.claude-code-*/webview/index.css`
2. Open `index.css` in a text editor
3. Search for `unicode-bidi:bidi-override`
4. Replace with `unicode-bidi:normal`
5. Restart your IDE

---

## Important Notes

- This is a **global** fix — applies to all projects
- Must be **re-applied after every extension update** (the file gets overwritten)
- Filed as an issue on [anthropics/claude-code](https://github.com/anthropics/claude-code/issues) requesting a permanent fix

---

## Claude Code Skill

The [`skill/`](skill/) directory contains a reusable Claude Code skill that automates the fix. Copy it to `~/.claude/skills/fix-rtl/` to use `/fix-rtl` in any project.

---

# תיקון RTL עבור Claude Code

## הבעיה

התוסף של Claude Code ב-VS Code / Cursor מכיל כלל CSS גלובלי שמכריח את כל הטקסט להיות מוצג משמאל לימין:

```css
* { direction: ltr; unicode-bidi: bidi-override; }
```

הערך `bidi-override` דורס את האלגוריתם הדו-כיווני (BiDi) של הדפדפן, מה שגורם לטקסט בעברית/ערבית להופיע הפוך ולא קריא.

לפני : 

<img width="687" height="513" alt="before" src="https://github.com/user-attachments/assets/75796990-26ba-4517-8ff2-185c9b4071f6" />


אחרי : 


<img width="638" height="324" alt="after" src="https://github.com/user-attachments/assets/d2f472ba-328a-475a-b1dc-6db028ece914" />


## התיקון

שינוי `bidi-override` ל-`normal`:

```css
* { direction: ltr; unicode-bidi: normal; }
```

זה שומר על כיוון בסיס LTR (מתאים לקוד), אבל מאפשר לדפדפן לטפל בתווי RTL בצורה טבעית.

## שלוש דרכים לתקן

### 1. הכי קל — כתבו בצ'אט של Claude Code:

```
please change unicode-bidi:bidi-override to normal in the webview CSS
```

### 2. עם סקיל — `/fix-rtl`

התקינו את הסקיל מתיקיית [`skill/`](skill/) וכתבו `/fix-rtl` בצ'אט.

### 3. ידנית

1. נווטו לתיקיית Extensions של ה-IDE (`.cursor/extensions/` או `.vscode/extensions/`)
2. מצאו את התיקייה `anthropic.claude-code-*`
3. פתחו `webview/index.css`
4. החליפו `unicode-bidi:bidi-override` ב-`unicode-bidi:normal`
5. הפעילו מחדש את ה-IDE

## הערות

- זהו תיקון **גלובלי** — חל על כל הפרויקטים
- יש לבצע מחדש **אחרי כל עדכון** של התוסף
- הבעיה דווחה ב-[anthropics/claude-code](https://github.com/anthropics/claude-code/issues)

---

## License

MIT
