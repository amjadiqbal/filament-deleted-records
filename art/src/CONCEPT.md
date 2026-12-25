# Art concept: Deleted Records

- **Job:** a recycle bin for Filament: lists the records spatie/laravel-deleted-models kept, shows their stored
  attributes, restores them or deletes them for good.
- **Concept family:** pixel. A pixel desktop: a "Deleted records" window lists the plugin's real demo rows
  (Umbrella Foods #5, INV-1042 #3, INV-1047 #8, INV-1049 #10, Initech #4; deleted by Sara Admin and Omar Editor,
  8 seconds to 2 weeks ago), the cursor presses Restore on INV-1042, and on the desktop the bin's lid pops and
  INV-1042 jumps back out, trailing cyan pixels.
- **Design philosophy ("Desktop Undo"):** the bin as everyone first met it, in square pixels, hard shadows and one
  selection colour; nothing smooth, nothing glowing.
- **Icon:** the same bin, lid knocked up, a document coming back out; drawn on a 32×32 grid, cyan tile.
- **Type:** Silkscreen (OFL) for the name and buttons, VT323 (OFL) for the list, JetBrains Mono (OFL) for the
  install line and maker's mark. Font files and licences in `fonts/`.
- **Palette:** desktop #D7DCE2 (dark #0F1A1F), ink #0B0D10, white, cyan #00A7C2, selection #BDEFF6. Solid fills
  only. Brown scan 0 on every image.
- **Human touch:** the pixel art is drawn by hand cell by cell (bin taper, ribs, the folded corner), the lid is
  off-centre, and the cursor is mid-click.
- **Rebuild:** `zsh art/src/render.sh` (set PLAYWRIGHT_CORE to any playwright-core install).
