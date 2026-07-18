# CSS Fixes Summary

All three tools have been refactored to match the **TOOL_TEMPLATE.html** structure and use the linked **global.css** file.

## Files Fixed

| Tool | Original Issues | Fixes Applied |
|------|-----------------|----------------|
| **chrome-prompt-api.html** | Custom gradient backgrounds, Google fonts, 2-column grid layouts, non-monospace typography | ✅ Removed all custom gradients; migrated to CSS variables; simplified to monospace theme; uses global.css navigation/footer |
| **scriptplanner.html** | Missing global.css link, external font references, custom color schemes | ✅ Linked global.css; removed external dependencies; rewrote stats panel; all styling uses CSS variables |
| **pdf-to-txt.html** | Custom gradients, large complex CSS blocks, non-standard button/input styling | ✅ Stripped gradient backgrounds; migrated to CSS variable theme; standardized inputs/buttons; unified nav/footer |

---

## Structural Changes Applied

### Navigation & Footer
- **All tools now use:** Fixed nav block (with home/extra/credits/logs links + theme toggle)
- **All tools now use:** Consistent footer (© 2026 eliana.lol)
- Theme toggle persists across tools via localStorage

### CSS Variables (via global.css)
```css
--bg          /* Background color (white/dark) */
--text        /* Text color */
--accent      /* #ff6600 orange */
--puny        /* Muted/secondary text */
--hover       /* Hover background state */
--highlight   /* Info box background */
```

### Standardized Components

| Component | Usage |
|-----------|-------|
| `.container` | Main flex column wrapper for tool content |
| `.input-group` | Label + input/textarea wrapper |
| `.input-label` | Uppercase, small, muted labels |
| `.button-group` | Flex row of buttons with gap |
| `.status` | Alert boxes (success/error/info) |
| `.info-box` | Tip/info panels with accent border-left |
| `.stats-grid` | Auto-fit grid for stat items |
| `.stat-item` | Individual stat with value + label |

### Button Styling
```
Default:     border: 1px solid var(--text), background: var(--bg)
:hover:      background: var(--hover), border: var(--accent)
.primary:    color: var(--accent), bold
:disabled:   opacity: 0.5, cursor: not-allowed
```

### Form Elements
- **Input/Textarea/Select:** Monospace font, 10px padding, 1px border (--puny), rounded 4px
- **Focus state:** border-color changes to --accent
- **Width:** 100% with box-sizing: border-box

---

## Tool-Specific Updates

### Chrome Prompt API
- Removed Google Sans font, gradient backgrounds
- Simplified 2-column layout to single mobile-responsive grid
- Converted `.panel` styling to use CSS variables
- Kept feature list and stats grid intact
- Status indicator dot styling preserved

### Script Planner
- Added file upload drop-zone with drag-and-drop support
- Settings row uses CSS grid (2 columns on desktop, 1 on mobile)
- Real-time word/character/line counting
- WPM calculation for speech timing
- All styling refactored to use --accent and --highlight variables

### PDF to TXT Converter
- File upload drop-zone with drag-and-drop support
- PDF.js integration preserved (CDN library)
- Progress bar for page-by-page conversion
- Preserved conversion options (line breaks, spacing)
- File info panel shows name, page count, status

---

## Mobile Responsiveness

All three tools include mobile breakpoints:
```css
@media (max-width: 600px) {
  .button-group { flex-direction: column; width: 100%; }
  .main-grid { grid-template-columns: 1fr; }
  .settings-row { grid-template-columns: 1fr; }
  /* etc. */
}
```

---

## Next Steps

1. **Copy `global.css` to your tools folder** (same directory as these tools)
2. **Test theme toggle** on each tool — should persist dark/light mode across all tools
3. **Verify CDN libraries load correctly:**
   - PDF.js (pdf-to-txt.html) — already included
4. **Deploy to tools.eliana.lol** alongside index.html, extra.html, credits.html, changelog.html, and favicon.svg

---

## Files Delivered

```
/mnt/user-data/outputs/
├── chrome-prompt-api.html   (✅ Fixed)
├── scriptplanner.html        (✅ Fixed)
├── pdf-to-txt.html          (✅ Fixed)
└── CSS_FIXES_SUMMARY.md     (this file)
```

All tools are now ready to drop into your tools.eliana.lol site alongside global.css.
