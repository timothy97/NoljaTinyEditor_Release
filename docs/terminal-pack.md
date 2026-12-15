# Nolja Tiny Editor Terminal Pack

Run PowerShell and Command Prompt in tabs below your document. The optional pack uses Windows ConPTY and targets Windows 10 version 1809 or later on x64.

## Install or check the pack

The **full** ZIP includes the signed terminal. With **base** or **standard**, extract `NoljaTinyEditor-pack-terminal.zip` beside the editor EXE to add it separately.

For a regular editor installation, close the editor and place all three files from a compatible officially signed Terminal Pack together under `tools\terminal` beside the EXE. Keep this layout in a local folder without junctions or symbolic links.

```text
NoljaTinyEditor.exe
tools\terminal\NoljaTerminalPack.dll
tools\terminal\manifest.bin
tools\terminal\manifest.sig
```

Start the editor and look for **Tools → Terminal**. The preview pack updater does not install or update the Terminal Pack. To disable it, close the editor and move the `tools\terminal` folder out of the installation.

- **Terminal is missing from Tools.** Check the folder layout, the three files and Windows support for ConPTY. An incomplete installation or an invalid manifest signature leaves the terminal commands unavailable. You can still edit files.
- **The command appears but the panel fails to open.** The editor checks the DLL against the signed manifest immediately before loading it on first use. A mismatched DLL or an incompatible interface can prevent opening. Close the editor, replace the complete set with a compatible copy and restart.


## Open and manage tabs

Choose **Tools → Terminal** or press **Ctrl + Backtick** (the `` ` `` key). The first time you open the panel this way, it starts PowerShell. To start directly in CMD, choose **Tools → New Terminal → Command Prompt (CMD)**. You can also use the command palette.

When both tools are installed, select **Terminal** or **Comm** on the status bar to switch panels. Each tab shows its running session count. If you use **Ctrl + Backtick** to switch from Comm to Terminal, press it again to return to Comm. Selecting the active status tab hides the panel.

- Press **+** or **Ctrl+Shift+Backtick** for another PowerShell. Use **Choose shell profile** beside **+** for either shell. The pack checks `PowerShell\7\pwsh.exe` under Program Files and uses Windows PowerShell if PowerShell 7 is missing. If the installed executable fails to start, check the error shown in the panel.
- Select a tab to see its output. A dot indicates new background output. Only the active tab shows **×**. Hovering over another tab leaves its close button hidden. If space is tight, open **Sessions and more actions** (More) to switch tabs or find hidden close commands.
- Drag the top divider to resize the panel. Use **Expand panel** and **Restore panel size** to switch between the expanded and previous sizes.
- **Hide** or toggle **Tools → Terminal** to keep programs running in the background. Reopen the panel to resume viewing their output.
- **Close** with **×** or press **Ctrl+Shift+W** in the terminal to close the active tab. **Ctrl+W** goes to the shell. Confirming the prompt for a running session stops programs in that session. Cancel is the default. Closing the last tab hides the panel. Reopen it to start a new default shell.
- Enter `exit` to close the current shell and its tab. The tab stays open while a child process is still connected to the console. On Windows 11 24H2 or later, [ReleasePseudoConsole](https://learn.microsoft.com/en-us/windows/console/releasepseudoconsole) lets the tab close once the last console client disconnects. Detached background tasks can keep running. If this API is unavailable or fails, the tab waits for all processes in the session's job to exit. When the last tab closes, the terminal panel hides automatically. Launch failures and exception statuses (exit codes with the high bit set) leave the tab open for diagnosis. **Restart** in More starts the same shell type in a new tab.
- Each panel has **eight session slots**. Starting sessions, ended tabs and sessions still being cleaned up count toward the limit. Close unused tabs and allow cleanup to finish before trying again.

## Keyboard and focus

These defaults apply when the terminal body has focus. While you compose text with an IME, finish or cancel the composition before using shortcuts.

| Key | Action |
| --- | --- |
| Ctrl+Tab or Ctrl+Page Down | Next terminal tab |
| Ctrl+Shift+Tab or Ctrl+Page Up | Previous terminal tab |
| Ctrl+Shift+C | Copy selected output |
| Ctrl+Shift+V or Shift+Insert | Paste into the shell |
| Ctrl+C | Copy and clear selected output. Without a selection, send Ctrl+C to the shell to interrupt a command. |
| Shift+F10 | Open the terminal context menu |
| Tab, Enter, Esc, Ctrl+A, Ctrl+Z, Ctrl+L | Send to the shell or foreground program |
| Shift+Page Up / Page Down or mouse wheel | Browse output |
| Ctrl+End | Return to live output while browsing history. At live output the shell receives this key. |
| F6 | Return to the editor. Further presses cycle through the main toolbar and back to the visible panel with the default bindings. |
| Shift+F6 | Focus the terminal controls. Use Tab or Shift+Tab to move, Enter or Space to activate, arrow keys in menus and Esc to dismiss a menu or return to the body. |

### Change the editor shortcuts

Edit `[Shortcuts]` in `NoljaTinyEditor.ini` beside the EXE. Saving this file in NTE reloads the shortcuts. If you use another editor, close NTE first. These are the defaults. The blank entry leaves New Command Prompt unassigned.

```ini
[Shortcuts]
ViewTerminal=Ctrl+`
TerminalNewPS=Ctrl+Shift+`
TerminalNewCmd=
```

For example, use `TerminalNewCmd=F9` if F9 is free. Set a value to `None` to remove a shortcut. Existing editor bindings win conflicts. Reserved combinations such as Ctrl+C, Ctrl+Tab, Ctrl+Shift+W, F6 and Ctrl+Alt combinations are unavailable for these three commands. An existing reassignment of F6 can override focus cycling. Use the Tools menu if a shortcut is unavailable.

## Starting folder and session lifetime

For file listings, the bundled terminal requests two-digit hours in PowerShell 7 and Windows PowerShell 5.1. This changes the session's short time format, including other commands that use that format. It preserves the 12/24-hour convention and leaves Windows settings and profiles untouched. Restricted PowerShell sessions and programs with custom formats can keep their own display.

Each new shell receives the parent directory of the active saved file. The host checks for an existing file and directory on a drive-letter path that fits the Windows `MAX_PATH` buffer. The pack validates the directory again before launch. Fixed, removable and RAM drives are supported. Unsaved and virtual documents, missing files or directories, UNC paths, mapped network drives and paths outside these limits use a validated local `USERPROFILE` directory. The panel indicates fallback and displays the starting directory. This label stays the same after a shell command such as `cd`. If neither location is usable, the session cannot start. Changing documents never changes an existing shell's working directory.

Hot Exit restores editor documents only. It does not start a shell or replay commands.

When you close the editor or apply an update that exits the app, one confirmation covers all starting and running sessions, including hidden ones. **Cancel** is the default. Older ABI 1 packs without a session count receive a general warning if their panel exists. Confirming this warning permits the normal document save or recovery flow to proceed. Cancelling a document save or failing to save recovery data keeps the window and sessions open. Shutdown of the panel starts at window destruction.

During Windows logoff or shutdown, the editor leaves the system query to Windows. A cancelled shutdown leaves the sessions intact. On a confirmed end-session notification, the editor requests terminal cleanup without another prompt. Forced process termination can skip these callbacks and lose pending output. The session job's kill-on-close policy is the fallback for contained child processes. Cleanup and shutdown timing on supported Windows versions still require field verification.

## Select, copy, paste and find output

Drag in either direction, then press **Ctrl+C** or right-click in the terminal body to copy and clear the selection. If the clipboard is busy, the terminal retries briefly. A failed copy leaves the selection available for another attempt. Holding Ctrl+C after copying does not interrupt the shell.

To keep the selection, use **Ctrl+Shift+C** or open the menu with **Shift+right-click** or **Shift+F10** and choose **Copy selection**. With no selection, right-click opens the menu.

Selecting either cell of a two-cell character includes the entire character once. Copy keeps typed spaces within the selection, excludes unused cells after the end of a line and places CRLF between hard lines. Rows joined by automatic wrapping are copied without an extra newline. Retained history keeps its original line lengths when the window gets narrower.

Selections follow the original rows as new output scrolls into view. Editing or losing any selected row, clearing its history or switching between the main and alternate screens invalidates the selection. A change of grid or display settings may also clear it. Select the text again before copying.

Press **Ctrl+Shift+V** or **Shift+Insert** to paste Unicode text. A line break, even at the end, can execute a command. Review the text before confirming a multiline paste. Ordinary paste converts line endings to carriage returns. Bracketed paste preserves them.

A paste must fit in the available input queue, up to 65,536 UTF-8 bytes including any bracketed paste markers. The pack rejects oversized input, invalid Unicode and unsafe controls such as Escape. If the queue is full, wait or paste smaller sections. Cancelling or losing the target session during confirmation discards the paste.

Choose **More → Find in terminal history** for a case-sensitive text search of the active session's screen and retained output. On the alternate screen, search covers only that screen. Enter moves to the next match and Shift+Enter moves to the previous one. Esc closes search. While the search box is active, typing and Korean composition belong to the search box. Switching tabs closes search.

The fixed grid displays Hangul syllables across two cells and stores supplementary characters as Unicode scalars. Supplementary characters in U+1F300–U+1FAFF and U+20000–U+3FFFD occupy two cells. Other supplementary characters occupy one. The grid attaches one following BMP mark to a base character in the same row for U+0300–036F, U+1AB0–1AFF, U+1DC0–1DFF, U+20D0–20FF, U+FE00–FE0F and U+FE20–FE2F. Additional marks and zero-width joiners are ignored. Complex emoji sequences can appear as separate symbols. Glyph coverage depends on the selected font and system fallback.

## Theme, caret, font and zoom

Use **More → Terminal background** to choose **Light**, **Dark** or **Program theme** (default) for the command area in all tabs. Text, selection and caret colors adapt to the background. Tabs, menus and the status bar continue to follow the editor. Existing `[Terminal]` settings (`Theme=Light`, `Theme=Dark` and `Theme=Program`) still work. Windows high contrast takes priority.

The caret follows the Windows blink setting while the terminal has input focus and is showing live output.

PowerShell history suggestions appear dimmed when PSReadLine marks them as faint (SGR 2). Pressing Enter submits only the input you have accepted or typed. Moving the caret inside an existing command keeps the rest of your input at its original brightness. High contrast, selected text and search results retain their normal highlight colors. Shells with custom prediction styles can look different.

Choose **Format → Preview Fonts** and select **Monospace** for **Terminal**. Use a fixed-width font. The editor checks the terminal setting first, then the shared monospace font and a fixed-width fallback. Panel controls use the editor's UI font.

In **More**, zoom terminal text from 50% to 200% in steps of 10 percentage points or reset to 100%. This applies across terminal tabs and leaves the editor and other packs at their own zoom levels. The editor saves the terminal font and zoom under `[PreviewFonts]` as `PreviewFont.terminal.2`.

## Scrollback and memory limits

Drag the scroll thumb on the right to browse retained rows, click the track to move by a page, or use the mouse wheel. Press **Ctrl+End** to return to live output. The thumb disappears when there is no scrollback or the shell uses the alternate screen.

Use **More → Scrollback** to choose 0, 500, 1,000 or 1,500 lines per session. In the editor's INI, `HistoryLines` in the `[Terminal]` section accepts any integer from 0 to 1,500. The default is 1,500. Zero disables scrollback. A smaller limit discards the oldest rows immediately in every open tab and applies to future tabs. Increasing it cannot recover discarded rows. Search and selection are rechecked against the retained rows.

The following are allocation bounds for the Windows x64 build with 4 KiB pages. They exclude allocator overhead, thread stacks, Windows and ConPTY internals and the shell processes. Committed storage and working set are different measurements.

| Allocation | Limit |
| --- | --- |
| Normal and alternate grids | 240 columns × 100 rows × 2 grids × 16 bytes per cell. Windows rounds 768,000 bytes to 770,048 bytes per session. |
| Scrollback | Up to 30 blocks of 50 rows, allocated on demand. Each block commits 192,512 bytes including page rounding. At the limit this adds 5,775,360 bytes per session. |
| All grid and history cells | 6,545,408 bytes per session, up to 52,363,264 bytes (49.94 MiB) across eight sessions, including sessions awaiting cleanup. |
| Session data | Each `TermSession` contains two 65,536-byte buffers for queued input and pending output, plus 1,700 × 16 bytes of row metadata. Each `TermLine` includes a physical row index, so rotating metadata can keep allocated blocks dense. The session's separate directory copy takes up to 520 bytes. |
| Panel data | One viewport copy of 384,000 bytes, 100 row IDs (800 bytes), 100 visual records (2,000 bytes) and eight selection ID arrays (102,400 bytes total) are included in `Panel`. |
| Drawing canvas | One 32-bit top-down bitmap, at most 64 MiB. Larger clients draw directly. The panel releases the previous bitmap before allocating its replacement. |
| Icon cache | The panel uses slot 0 only. The shared cache accepts 25 nonzero symbol IDs, each at most 64 × 64 × 2 bytes, plus a 64 × 64 × 4-byte scratch buffer. The steady upper bound is 221,184 bytes. A scratch replacement can transiently add 16,384 bytes. |

The standalone render comparison in `tests/terminal/test_render.c` reports the compiled structure sizes and compares partial and full bitmap updates in memory. Its forced DPI, language, theme and contrast combinations do not test a physical display or the Windows accessibility settings.

## Compatibility and verification

The pack supports interactive commands and builds, SGR colors, cursor movement, erase controls and an alternate screen. Each tab has its own ConPTY. The grid is limited to 240 columns and 100 rows. Applications that require full VT emulation, mouse reporting or complex grapheme shaping may display or behave incorrectly. Resizing leaves existing scrollback lines at their original widths.

Testing on **Windows 11 x64 build 26300.10251** included real ConPTY sessions, PowerShell 7 with PSReadLine, CMD and Korean IME commit and cancellation. Windows 10 version 1809 remains unverified on an actual machine. Real Hanja candidate selection and Windows clipboard integration also remain unverified. Clipboard tests used an in-memory substitute. Simulated display settings do not establish behavior on physical monitors.
