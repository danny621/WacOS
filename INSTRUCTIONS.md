# Installing WacOS with the green-button full-screen fix on a second laptop

Instructions for a Claude Code session on that laptop.

I want my WacOS on this laptop to behave like the one on my main laptop. Another Claude session built a fix there on 1 December 2026 and wrote these notes for you. You have no memory of that work, so read all of this before doing anything.

**How to work with me:** I am not a programmer. Use plain, short English. Ask me before every download, install, restart of WacOS, or deletion. Never close my open apps. This laptop is used for live events, so do not start this shortly before one.

## What this is

WacOS (https://github.com/renzyxx/WacOS) is a Mac-look desktop shell for Windows 11. On it, the green title-bar button only "maximises". The fix makes it a real Mac-style full screen:

- the app covers the whole screen; menu bar, Dock and the window's title bar are hidden;
- mouse at the top edge: the menu bar and the title bar slide down; mouse away: they go back;
- mouse at the Dock's edge: the Dock comes back;
- Chrome and other Chromium browsers also hide their tabs and address bar until the mouse touches the top;
- leave with the green button, Esc, Ctrl+Win+F or Win+Down; Alt + green does the old zoom;
- optional: the full-screen window gets its own virtual desktop, shown by name in Mission Control.

It is offered to the WacOS developer as pull request renzyxx/WacOS#408 (open, no answer yet as of 1 Dec 2026). Do **not** post, comment, push or change anything on GitHub.

## Where the code is

My public fork: `https://github.com/danny621/WacOS`

- Branch **`daily-build`**: everything, exactly what runs on my main laptop (head `d7cebd9`). Build this one.
- Branch `green-button-full-screen`: the pull request (6 commits). Leave it alone.
- Branch `title-bars-after-full-screen`: two small fixes on their own (also inside `daily-build`).

All of it sits on top of upstream commit `db39716`, which is WacOS **build-62** plus documentation.

## Before you start: check and tell me

1. Is WacOS installed, and which edition? Regular (C++) is `%LOCALAPPDATA%\Programs\WacOS\bin`. Rust beta is `%LOCALAPPDATA%\Programs\WacOS-Rust\bin`. `%APPDATA%\Shell\beta.txt` has `edicao=cpp` or `edicao=rust`. The fix exists **only for the regular edition**; the Rust edition's source is not public.
2. Which build is installed? `bin\versao.txt` (line 1 = build name, line 2 = the commit).
3. Is WacOS the Windows login shell? Check `HKCU\Software\Microsoft\Windows NT\CurrentVersion\Winlogon` value `Shell`, and scheduled task `WacOS`. On the main laptop it is, and Windows Explorer does not run by default.
4. Are `git` and "Visual Studio Build Tools 2022" with the C++ workload and a Windows 10/11 SDK installed? (`vswhere.exe` under `Program Files (x86)\Microsoft Visual Studio\Installer`.) The build tools are a download of several GB: ask me first.

If WacOS is not installed at all, I install it myself from the official releases page. Note: on the main laptop Windows Defender flagged the installer (the project says this is a false positive; I chose to keep it). Tell me if Defender complains here and let me decide.

## Steps

1. **Back up first.** Copy `%APPDATA%\Shell` (skip `indice.db`) and the four files named in step 5 to a dated backup folder in `Downloads`.
2. **Get the code** into a new folder, for example `C:\Users\<me>\Downloads\WacOS-src`:
   `git clone --branch daily-build https://github.com/danny621/WacOS.git WacOS-src`
3. **Match the installed build.**
   - Installed build is **build-62**: build `daily-build` as it is.
   - Installed build is **newer**: add the upstream remote (`https://github.com/renzyxx/WacOS.git`), fetch, and rebase `daily-build` onto the commit in `versao.txt` (or onto upstream `main` if I agree to update WacOS first). The project changes fast and has rewritten its history before, so expect conflicts in `src/janelas/macjanela.cpp`, `src/shell/main.cpp`, `src/shell/dock.cpp`, `src/shell/menubar.cpp`, `src/shell/mesas.cpp`, `src/shell/janelas.cpp`. If the developer has merged or rewritten the feature by then, stop and tell me: I may not need this at all.
   - Source files are UTF-8, most with a BOM, with CRLF line endings. Keep them that way (plain `sed -i` converts them to LF).
4. **Build** from the repo root in a normal command prompt (not from inside another shell's directory tricks):
   `build.cmd janelas`, then `build.cmd shell`, then `build.cmd ajustes`. Output goes to `WacOS-src\bin`. Each must end with exit code 0. `build.cmd` finds the build tools itself.
5. **Install four files** into `%LOCALAPPDATA%\Programs\WacOS\bin`: `WacOSShell.exe`, `WacOSSettings.exe`, `WacOSWindow.dll`, `WacOSWindow32.dll`. Ask me for a good moment, then:
   - quit WacOS cleanly: `WacOSShell.exe --sair` from its `bin` folder, wait, and confirm no `WacOSShell.exe` process is left;
   - copy the four files (compare hashes afterwards);
   - start it again: `Start-ScheduledTask -TaskName WacOS` (or start `WacOSShell.exe` if there is no such task).
   - If this laptop runs the **Rust beta**: quit it with its own `WacOSShell.exe --sair`, copy the files into the regular edition's folder, then run `WacOS-Rust\bin\WacOSTroca.exe --para-cpp`. That is WacOS's own switcher; it repoints the login shell and the task. `--para-rust` switches back. Ask me before switching editions.
6. **Settings.** File `%APPDATA%\Shell\ajustes.txt` is UTF-8 with BOM, CRLF, `key=value`. The running shell rewrites the whole file, so edit it **only while WacOS is stopped** (between the quit and the start in step 5), or use System Settings > Experimental (type "experimental" in its search box):
   - `atualizacao_automatica=0` — required. An automatic update, or pressing "Update Now", overwrites the four files and removes the fix.
   - `verde_tela_cheia=1` — green button goes full screen.
   - `verde_tela_cheia_mesa=1` — own desktop for the full-screen window. It uses Windows' virtual desktops, so it only works while `explorer.exe` is running; without it the window just stays on the current desktop.
   - `verde_tela_cheia_esc` — Esc leaves full screen; on unless set to `0`.
7. **Check it.** Open a simple window of your own (not my apps), click its green button and confirm: it covers the screen, the menu bar and Dock hide, the top edge brings the bar back, Esc returns it to its old size. Then tell me to try it myself on Chrome and the apps I use.

## Traps the first session hit

- A shell built from source has no version stamp of its own. If it runs from its own `bin` folder with automatic updates on, about 90 seconds after start it "updates" itself and the installed edition takes over. Installing into `Programs\WacOS\bin` (which keeps the installed `versao.txt`) and turning updates off avoids this.
- A WacOS start or quit rewrites `ajustes.txt` and `dock.txt`. That is why step 1 is a backup and step 6 says when to edit.
- While Windows reports "a full-screen app is running" (a video or game in full screen, sometimes just a maximised window in front), WacOS does not add Mac buttons to windows. `daily-build` retries by itself every 3 seconds and when a window comes to the front. If windows still have no Mac buttons, restart WacOS at a moment when nothing is in full screen (post the registered message `ShellReiniciar` to the window of class `ShellMensagens`, or quit and start as in step 5).
- Rebuilding the shell does not disturb the running one, because the build output is in the source folder. Only step 5 touches the installed copy.
- Do not click blindly on my desktop. If you must click, compute the position from your own test window's rectangle and check it is the foreground window first; bring a window forward with `SetForegroundWindow`, never with a click.
- Emergency keys from the project: Ctrl+Alt+Shift+F12 quits WacOS; the F11 variant brings Windows Explorer back.

## Known limits (tell me, do not hide them)

- Regular (C++) edition only.
- Apps whose top bar is part of the page (VS Code, Claude, other Electron apps) keep their bar in full screen; only the three buttons hide. Firefox keeps its tabs.
- Esc cannot tell when a Chromium text box is in use, so Esc leaves full screen there too. `verde_tela_cheia_esc=0` turns Esc off.
- The window grows first and the desktop slides right after; on a Mac it is one movement.
- A WacOS crash while a window is on its own desktop leaves that desktop behind (close it in Mission Control with its X).
- The built-in WacOS apps (Finder, TextEdit...) were not rebuilt, so the "no shadow left on another desktop" fix does not cover their own windows.
- Tested on one laptop only: Windows 11 (26200), one screen, 1920×1200 at 125%. Not tested: two monitors, 32-bit apps.

## Going back

Quit WacOS (`--sair`), copy the four original files back from the backup, set `atualizacao_automatica=1` again if I want updates, start WacOS. My settings folder backup restores everything else.

## Licence

WacOS is "source-available": it allows building it and running it on my own PCs for personal use and sending pull requests, and forbids redistributing builds. So build it on this laptop from source as described; do not copy or share the built files anywhere else. If this laptop is not mine personally, tell me so I can decide.
