# ClipOCR

**Выдели текст на экране — получи его в буфере обмена.**

ClipOCR is a lightweight Electron desktop utility for selecting a screen region or opening an image, recognizing Russian and English text with Tesseract.js, and copying the result to the clipboard. It also includes optional translation, OCR history, and an opt-in clipboard manager.

## Project status

Current development snapshot: **0.6.0 pre-release**. This repository is not a stable 1.0.0 release. The first public installer is planned for Windows x64 after the clean-install, upgrade, OCR, hotkey, multi-monitor, and uninstall smoke tests have passed.

## Main features

- Region capture with monitor selection and a configurable global shortcut.
- Russian and English OCR, image-file recognition, and clipboard image recognition.
- Automatic copy, editable result, OCR history, and optional translation.
- Optional clipboard history with search, categories, pinned snippets, and backup/restore.
- Light/dark themes, system tray, and optional Windows startup.
- Local OCR processing; the first use downloads language models, which are cached locally.

## Development

Requires Node.js 24 or newer. Install dependencies with `npm install`, run tests with `npm test`, and launch with `npm start`. Build a Windows x64 NSIS installer with `npm run dist:win`.

See the full README and release checklist in the source snapshot. Clipboard history is disabled by default and stores local, unencrypted text when explicitly enabled. Translation sends selected text to the third-party MyMemory service.

## License

MIT. See `LICENSE`.
