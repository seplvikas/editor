# WordEditor

A production-grade, Microsoft Word–like rich-text editor built with **React + TypeScript + Vite + Tiptap (ProseMirror)**.

## Features

- **Rich text formatting** — bold, italic, underline, strikethrough, subscript, superscript, font family, font size, text color, highlight, clear formatting
- **Paragraph** — headings (H1–H4), blockquote, code block, alignment (left/center/right/justify), bullet/numbered/task lists, indent/outdent, line spacing
- **Insert** — tables (resizable with picker, add/remove rows & columns, merge/split), images (paste/drag/upload), links, horizontal rule, page break, symbols, task lists
- **Page layout** — A4/Letter/Legal/A3/A5, portrait/landscape, margin presets, paper-style canvas with ruler and zoom (25 %–300 %)
- **Review** — Find & Replace (with case/whole-word), word count (pages, words, chars, paragraphs, sentences), undo/redo
- **File** — New, Open, Save (autosaved every 3 s + on shortcut), Save As, Delete, Import (`.docx`, `.html`, `.txt`), Export (`.docx`, `.html`, `.txt`, Print/PDF)
- **Document manager** — all documents stored in `localStorage`, listed with timestamps
- **Themes** — light & dark
- **Keyboard shortcuts** — `Ctrl+S` save, `Ctrl+P` print, `Ctrl+F` find, `Ctrl+O` open, `Ctrl+Shift+N` new, `Ctrl+Enter` page break, plus all standard formatting shortcuts from Tiptap (`Ctrl+B/I/U`, etc.)
- **Autosave** with dirty/unsaved-changes guard on page unload

## Tech

- React 18 + TypeScript + Vite
- Tiptap 2 (ProseMirror) for the editor core
- `docx` + `file-saver` for `.docx` export
- `mammoth` for `.docx` → HTML import
- `zustand` for app state

## Getting Started

```bash
npm install
npm run dev
```

Then open http://localhost:5173.

To build for production:

```bash
npm run build
npm run preview
```

## Project Layout

```
src/
  App.tsx                 # Top-level wiring (editor, ribbon, dialogs, autosave)
  main.tsx                # React entry
  store.ts                # Zustand store (page setup, zoom, theme, save status)
  storage.ts              # localStorage doc index + load/save/delete
  io.ts                   # Import/export (.docx/.html/.txt/print)
  shortcuts.ts            # Global keyboard shortcuts
  editor/
    extensions.ts         # Tiptap extension wiring
    EditorSurface.tsx     # Paginated paper canvas
    extensions/
      FontSize.ts         # Custom textStyle font-size attribute
      LineHeight.ts       # Custom line-height attribute
      PageBreak.ts        # Custom page-break node
  components/
    TitleBar.tsx
    StatusBar.tsx
    Dialog.tsx
    FindReplace.tsx
    WordCount.tsx
    DocsManager.tsx
    ribbon/
      Ribbon.tsx
      Controls.tsx
      tabs/
        FileTab.tsx
        HomeTab.tsx
        InsertTab.tsx
        LayoutTab.tsx
        ReviewTab.tsx
        ViewTab.tsx
  styles/
    index.css ribbon.css editor.css dialogs.css
```

## Notes

- Documents are stored in the browser's `localStorage`. If you want server persistence, swap the functions in `src/storage.ts` with API calls.
- `.docx` export covers paragraphs, headings, alignment, bold/italic/underline/strike, sub/superscript, colors, font family/size, lists, tables, page breaks, and images (data-URLs or same-origin URLs).
- The PDF export uses the browser's print-to-PDF (Ctrl+P → "Save as PDF"). A dedicated print stylesheet is included.
