# Studio redesign

This is the target design for the Generate view. It was agreed as HTML mockups (round 3 in the Omarchy Plugin Explorer, built on a faithful kit of `/usr/share/omarchy/shell/Ui`) and then reviewed twice. This branch ports it to QML.

## Layout

- **Header:** title, Generate / Upscale `ButtonGroup`, then History and Settings icon actions.
- **Recipe (left column):** Sources, Themes, References and Shared prompt. Sections have no numbers.
  - **Sources:** an image tray. The empty state is an add tile plus a path `SearchField`. Each image has a badge and its filename, and a 24 px ×.
  - **Themes:** one row per target theme. Each row has a framed palette strip, "N/4 refs" and a ×. The focused row shows a 3 px accent bar and "References ›".
  - **Add theme:** opens an inline visual browser with at least 3 columns, a filter field, ✓ on selected themes, and "Done · Esc".
  - **References:** taken from the focused theme's wallpapers, with the first two pre-picked. The limit comes from the model (default 4), and the warning colour appears only at the limit.
  - **Shared prompt:** stays in the recipe, not in a bottom composer, because a composer invites edit → send → pay loops.
- **Output (right column):**
  - **Hero:** the current output with a badge title, status, and the billing line ("reported $0.04 · 40 s" or "no charge reported").
  - **Batch grid:** sources × themes. Theme names are headers over framed palettes. Each cell has a status strip with a glyph and a word.
- **Actions:** Saved to X ✓ / Retry save · free / Save as… / folder / New variation · $0.04.
- **Footer:**
  - A status line on top.
  - Clear on the left. It is disabled while busy or when there is nothing to clear, and its tooltip says what it keeps.
  - The estimate in `bodySmall`.
  - The primary button on the right: Stop while running, otherwise "Generate N remaining · $X".
- **Narrow windows (< 820 px):** a single column. A recipe summary row ("N sources · N themes · prompt — Edit recipe") appears under the header.

## States

Each output is `planned | generating | upscaling | saved | savefailed | failed | notsubmitted`. It can also carry the flags `upscaleFailed` (the edit is kept) and `previous` (it came from an older recipe).

A status never relies on hue alone: each has a glyph plus a word. This matters because Hackerman's `urgent` colour is green.

| Running (a) | Stopped on failure (b) |
|---|---|
| ![a](studio-a.png) | ![b](studio-b.png) |
| **First run, theme browser open (c)** | **Prompt edited after a run (d)** |
| ![c](studio-c.png) | ![d](studio-d.png) |

Narrow window:

![narrow](studio-narrow.png)

The rules follow README "Use":

- Completed outputs auto-save.
- A batch stops on the first failure or on Stop, and the rest stay "Not submitted".
- Each output has one paid path: a failed output points to the footer's "Generate N remaining".
- Retrying a save is free.
- Changing inputs, references, the prompt or the model starts a new recipe. Outputs from the old one are marked "Previous recipe".

## Port plan

| Mockup part | QML |
|---|---|
| Header | `AppHeader.qml` |
| Recipe column | `GenerateForm.qml`, `SourceImages.qml`, `PromptInput.qml`, `ThemeReferences.qml` |
| Theme rows and browser | replaces `OutputSelector.qml`; new `ThemeRow.qml`, `ThemeBrowser.qml` |
| Hero, batch grid, cells | `ResultView.qml`; new `BatchGrid.qml`, `OutputCell.qml` |
| Actions | `ResultActions.qml` |
| Footer | `FooterBar.qml` |
| Output states | `JobController.qml` / `OutputPlan.qml` expose the status per output |
| Narrow layout | `AppContent.qml` (single column below 820 px, summary row) |

Verification: render each state offscreen and compare it against mockups a–d at the same frame and theme, then check a light theme (Catppuccin Latte) and Hackerman.
