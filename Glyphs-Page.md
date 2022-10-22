# Layout

![Glpyhs page layout](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/glyphs_page_2022-10-22.png)

* Use the primary mouse button to draw, the secondary mouse button to erase.
* The pinkish area on the canvas shows the ignored part of the canvas.
* Every canvas tool has a shortcut key, hover on them to see what they are. Clipboard and history shortcuts only work when the canvas is focused (indicated by a blue rectangle around the canvas). You can click the empty space around the canvas to focus on it without drawing.
* The width spinner controls per-glyph width. Per-glyph width is ignored if the font is monospaced, but this is not yet visible on the gui. For now, if your font is monospaced, keep this value same with the default glyph width setting.
* You can select multiple glyphs on the glyph list to remove.

## Canvas Tools

| Icon | Action |
| :---: | :--- |
| ![Undo icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_history_undo.png#gh-light-mode-only) ![Undo icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_history_undo.png#gh-dark-mode-only) | Undo. |
| ![Redo icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_history_redo.png#gh-light-mode-only) ![Redo icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_history_redo.png#gh-dark-mode-only) | Redo. |
| ![Cut icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_clipboard_cut.png#gh-light-mode-only) ![Cut icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_clipboard_cut.png#gh-dark-mode-only) | Cut. |
| ![Copy icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_clipboard_copy.png#gh-light-mode-only) ![Copy icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_clipboard_copy.png#gh-dark-mode-only) | Copy. |
| ![Paste icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_clipboard_paste.png#gh-light-mode-only) ![Paste icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_clipboard_paste.png#gh-dark-mode-only) | Paste from the application clipboard. |
| ![Import clip icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_clipboard_import.png#gh-light-mode-only) ![Import clip icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_clipboard_import.png#gh-dark-mode-only) | Paste from the system clipboard. |
| ![Flip horizontal icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_flip_horizontal.png#gh-light-mode-only) ![Flip horizontal icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_flip_horizontal.png#gh-dark-mode-only) | Flip canvas contents horizontally. |
| ![Flip vertical icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_flip_vertical.png#gh-light-mode-only) ![Flip vertical icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_flip_vertical.png#gh-dark-mode-only) | Flip canvas contents vertically. |
| ![Rotate left icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_rotate_left.png#gh-light-mode-only) ![Rotate left icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_rotate_left.png#gh-dark-mode-only) | Rotate canvas contents counter-clockwise. |
| ![Rotate right icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_rotate_right.png#gh-light-mode-only) ![Rotate right icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_rotate_right.png#gh-dark-mode-only) | Rotate canvas contents clockwise. |
| ![Move left icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_move_left.png#gh-light-mode-only) ![Move left icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_move_left.png#gh-dark-mode-only) | Move canvas contents 1 pixel left. This will clip the left-most column. |
| ![Move right icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_move_right.png#gh-light-mode-only) ![Move right icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_move_right.png#gh-dark-mode-only) | Move canvas contents 1 pixel right. This will clip the right-most column. |
| ![Move up icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_move_up.png#gh-light-mode-only) ![Move up icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_move_up.png#gh-dark-mode-only) | Move canvas contents 1 pixel up.  This will clip the top-most row. |
| ![Move down icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_move_down.png#gh-light-mode-only) ![Move down icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_move_down.png#gh-dark-mode-only) | Move canvas contents 1 pixel down.  This will clip the bottom-most row. |
| ![Symmetry icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_symmetry.png#gh-light-mode-only) ![Symmetry icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_symmetry.png#gh-dark-mode-only) | Toggle horizontal symmetry. The symmetry axis will be the half of the glyph width. |
| ![Erase icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/light/pxf_canvas_erase.png#gh-light-mode-only) ![Erase icon](https://raw.githubusercontent.com/mimoguz/pixelj/main/.github/wiki/icons/dark/pxf_canvas_erase.png#gh-dark-mode-only) | Clean the canvas. |

# Add Dialog

To-do.
