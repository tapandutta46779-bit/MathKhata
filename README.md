# Math Notebook

Math Notebook is a local-first mathematical notebook and research workspace for laptops. Its page is the interface: write structured mathematics and ordinary notes directly on ruled lines, then return later without losing layout or mathematical editability.

Version 1.0 public beta runs as an installable macOS, Windows, or Linux desktop application and as a browser/PWA build. It supports a physical keyboard, trackpad or mouse, and optional microphone access. It has no account, cloud notebook database, personal tracking, or API-key requirement. The public website uses cookie-free aggregate Cloudflare Web Analytics; the desktop application does not. The desktop speech model is downloaded once on first use and cached locally; recorded audio is then transcribed on-device.

## Why I built MathKhata

I built MathKhata as an MIT-licensed, local-first workspace for mathematical research. It’s for students and independent researchers who want to keep editable notation, calculations, graphs, and notes together without needing an account or a cloud notebook. My own research gives me concrete problems to build around:

- **Circulant weighing matrices.** The order-155, weight-100 case falls within the scope of [Strassler’s 1997 table](https://dmgordon.org/circulant-weighing-matrices/) and was still explicitly listed as open in [Arasu, Gordon, and Zhang’s 2021 Table 10](https://www.riversideresearch.org/uploads/2021ArasuGordonZhang-Reprint-CWPaper.pdf#page=12). My [2026 preprint](https://hexagonmath.org/2612.01038v1) proves nonexistence: a matrix with 100 nonzero entries per row would have to fit them into only 31 positions.
- **A 15-year-old MathOverflow question.** In [2011, Wadim Zudilin asked](https://mathoverflow.net/questions/51186/positivity-of-polynomial-sequences-via-generating-series) whether a nonnegative Gaussian binomial transform forces its polynomial inputs to have nonnegative coefficients. My [manuscript](https://github.com/tapandutta46779-bit/math-research-public/blob/main/manuscripts/gaussian-binomial-transform/gaussian-binomial-transform.pdf) gives a two-input counterexample and goes further: it characterizes which polynomials can occur at a specified index.
- **OEIS A396949.** My [paper linked from the OEIS entry](https://oeis.org/A396949/a396949.pdf) refutes its proposed counting rate and gives the leading asymptotic.

I’d use Codex to expand regression tests for notation and notebook export, improve contributor documentation, and make desktop releases easier to verify. I develop the mathematical ideas and arguments myself. I use Codex to formalize arguments, polish final drafts, format LaTeX, and write up the related literature.

## Desktop application

The desktop build packages the complete notebook, MathLive keyboard and menus, Symbols, Voice, optional AION assistance, 2D/3D graphing, Geometry, Scientific workspace, and floating calculator. Notebook work, deterministic mathematics, and cached speech recognition work offline. The renderer is sandboxed and has no Node.js or unrestricted filesystem access.

```sh
npm install
npm run desktop:dev
npm run desktop:make:mac
```

Use `npm run desktop:make:win` on Windows and `npm run desktop:make:linux` on Linux. Native installers must be built and signed on their target operating systems before public publication. Complete release, signing, privacy, and verification guidance is in [docs/DESKTOP_RELEASE.md](docs/DESKTOP_RELEASE.md).

## Web development

Requires Node.js 20.19+ (verified with Node 24.18.0). From the repository root:

```sh
npm install
npm run dev
npm run typecheck
npm run lint
npm test
npm run test:e2e
npm run build
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173) after `npm run dev`.

## Keyboard shortcuts

- `Command-Z` / `Ctrl-Z`: undo the last notebook action.
- `Command-Shift-Z` / `Ctrl-Shift-Z`: redo.
- `Command-S` / `Ctrl-S`: save immediately.
- `Escape`: stop editing, leave the active tool, or clear selection.
- `Delete` / `Backspace`: delete the selected object when its content editor is not active.
- `M`: activate Math insertion when focus is not in an editor.
- `T`: activate Text insertion when focus is not in an editor.
- `V`: open voice insertion when focus is not in an editor.
- `Command-D` / `Ctrl-D`: duplicate the selected page object when content editing is inactive.
- `Tab`: accept the quiet arithmetic result shown beside a complete numeric expression. Inside an incomplete fraction/root/template, Tab keeps its normal MathLive navigation behavior.

## Local calculation

Pure arithmetic is evaluated instantly and locally. For example, entering `6 × 4` shows `24` in a small right-side suggestion; click it or press Tab to place `=24` on the same line. No steps are added.

Integrals, higher/partial derivatives, limits, finite sums/products, variable equations, bounded nested integrals, double/triple antiderivatives, the classical Gaussian integral, numeric determinants, RREF matrices, gradients, and Laplacians show an optional local solve action. The symbolic engine is bundled with the app, loaded only after that action, and never sends the expression to a server. A reliable result can be added on the next ruled line; an unsupported form produces an explicit note instead of an invented answer.

Long expressions are kept as one structured MathLive expression but rendered through a genuine multiline environment. They continue onto later ruled lines, grow the page flow, and keep the on-screen keyboard/menu controls in reserved space instead of covering the notation.

## Whole-page assistant

The compact right-side Page assistant reads the complete current page through the read-only document-context boundary. It preserves ruled-line/spatial order, treats notes as context, proposes separate problems or equation systems, flags likely voice corruption, and lets the writer split, join, or confirm groups before solving. It is closed by default, remembers that choice across reloads, and never changes page content without an explicit action.

Deterministic page analysis remains the reliable foundation. In the packaged desktop app or local development, AION can optionally use Qwen3 8B through Ollama. The public website offers **Private on-device** Qwen3 8B through WebLLM/WebGPU (approximately 4.62 GB on first setup, then browser-cached) and **Fast online** Mistral Small 3.1 24B through Cloudflare Workers AI (no model download, mobile-friendly, subject to the free daily allowance). The mode is explicit and remembered. Online mode sends the current page context and question for processing; private mode does not. Deterministic grouping and CAS remain independent verification layers, and notebook editing never depends on AI availability. Details are in [docs/LOCAL_MODEL_PATH.md](docs/LOCAL_MODEL_PATH.md) and [docs/PRIVACY.md](docs/PRIVACY.md).

## Data and backups

Notebook data is stored locally in IndexedDB and can be exported as validated, versioned JSON. See [docs/BACKUP_AND_RECOVERY.md](docs/BACKUP_AND_RECOVERY.md) for source-code backup and recovery.

To install the safe post-commit Google Drive backup and create a milestone snapshot:

```sh
./scripts/install-git-hooks.sh
./scripts/backup-to-drive.sh --snapshot
```

## Voice status

Chrome Web Speech support is used in Chrome when genuinely available. Electron does not reliably provide Chrome's hosted recognition service, so the desktop build records microphone PCM only after permission and runs a cached local Whisper speech model in a sandboxed worker. Its model files are downloaded from Hugging Face on first use; audio is not uploaded. Nothing is simulated. One utterance may contain both mathematics and ordinary language: “x equals six, then y equals eight” becomes two math lines, while an unfamiliar prose phrase remains text. “Then”, “next line”, and “new line” continue on the next ruled line. Every Symbols-palette item has a tested spoken example. A final transcript may receive an optional AION second pass in desktop/local development; the immediate deterministic candidate remains usable when it is unavailable. See [docs/VOICE_EXPERIMENT.md](docs/VOICE_EXPERIMENT.md).

## Product scope

The app includes an always-available ruled-line composer with Auto/Math/Text intent, structured multiline MathLive editing, full on-demand keyboard/symbol controls, mixed voice dictation, mouse/trackpad page drawing, geometric drawing tools, quick arithmetic, advanced local CAS actions, whole-page deterministic analysis, and optional AION assistance. A separate research workspace provides local interactive 2D graphs, 3D surfaces, dynamic geometry, and scientific calculation, while a floating calculator stays available over every section. Math Notebook follows the familiar expression-list and direct-manipulation workflow, but it does not claim proprietary Desmos code or complete one-for-one Desmos feature parity; the verified remaining gaps are recorded in [docs/audits/desmos-workspace-2026-08-09/README.md](docs/audits/desmos-workspace-2026-08-09/README.md).
# License

Original Math Notebook source is licensed under the [MIT License](LICENSE), copyright 2026 Mohit Dutta. Dependencies, bundled fonts, and downloaded AI models retain their respective licenses; the MIT grant does not relicense third-party material.
