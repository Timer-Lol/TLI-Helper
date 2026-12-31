# TLI Helper

A single overlay for **Torchlight: Infinite** minigames — **Tartarus**, **Vorax (Surgical Preparation)** and **Arcana** (the tarot board). It follows the game's log, switches to whichever minigame you open on its own, reads the screen and shows the best move with a click marker.

Fan-made tool, not affiliated with or endorsed by the game's makers. It only reads the game window and `UE_game.log` — it never clicks, types, reads game memory or touches game files.

<img src="screenshots/tartarus-preview.png" width="640" alt="The Tartarus card over the game: Go to Cell 9 with its alternatives, the click marker on Cell 9, and the collapsed bar below">

*Tartarus card at 100 % scale over the game: the advice, its alternatives, the click marker on the target cell, and the collapsed bar.*

<img src="screenshots/control-window.png" width="440" alt="TLI Helper's control window: the card live on the left, every setting in tabs, minigame scores and the update button">

*The control window of the current build (1.0.5): the card live on the left, every setting in tabs, your minigame scores and the update button.*

<img src="screenshots/card-idle.png" width="300" alt="The TLI Helper card when no minigame is open">

*The card when no minigame is open.*

## Download

**[Latest release →](https://github.com/Timer-Lol/TLI-Helper/releases/latest)** — grab `tli-helper.exe` (the `READ-ME-FIRST.txt` in the release has the same guide as below).

- One Windows executable, nothing to install (Windows 10/11, 64-bit).
- Not code-signed: SmartScreen may say *"Windows protected your PC"* → **More info** → **Run anyway**.
- Windows 10 2004 or newer is needed for the click-through board marks over Arcana.
- The helper updates itself: at start it checks this repo's latest release and downloads a newer `tli-helper.exe` next to itself (on by default).

## Quick start

1. In the game: **Esc → Account Related → Enable Log**, then log in again.
2. Play in **borderless or windowed** mode (exclusive fullscreen can't be captured).
3. Run `tli-helper.exe` and open a minigame. The card switches to it by itself and shows the advice whenever there is a choice on screen.

The card sits top-right; drag it anywhere. `Ctrl` + mouse wheel over it changes its opacity. Its `×` quits, `–` collapses it to a thin bar, `≡` opens the control window, the circular arrow reads the screen now.

## Features

### One overlay, all minigames
- Follows the game log's season tags: `S16` → **Tartarus**, `S13` → **Vorax**, `S9` → **Arcana**. No picking a helper.
- The card re-themes for the active minigame (ember TARTARUS, green VORAX, gold ARCANA).
- Reads the log from the top, so a minigame already open is picked up at once.

### Tartarus
- Full helper: screen reader, solver, advice and click marker.
- Thinking depth (playouts): 9,600 default (Standard); 24,000 Better; 48,000 Best.

### Vorax (Surgical Preparation)
- Screen reader, instrument tracking, solver and click marker.
- Solver speeds: Fast / Thorough / Deep, plus race builds (`pest`, `boneSentry`, `agito`, `aemberon`; add `-only` to always take that build's instruments).
- Default score goal 860,000 (up to 1,100,000); answer time limit 1,000 ms by default.

### Arcana (tarot board)
- Board tracked from the game log and screen pictures; next move 0.15 s after the last change.
- Live marks over the game: every tile's number, **GO** on the tile to move to, tiles not read yet, a frame round the card to play or the refill die, gold board outlines with **YOUR PIECE** in cyan, mid-round and alignment banners.
- **Board map** (`Ctrl+Alt+F`, or **Fix** on the card's "your tile" row): every tile in its colour; tap a tile, your life, the die, a chest or a hand card to correct it — the move is worked out again. The control window's **Board** tab shows the same map.
- Boards opened mid-way: `Ctrl+Alt+↑` / `Ctrl+Alt+↓` move YOUR PIECE's outline, `Ctrl+Alt+Enter` says it is on your tile.
- Icon guide, card guide, a lining-up card when the board isn't aligned, and the report tip.
- Solver settings in `settings.ini`: objective, target, rollouts, fog, smart, save-upgrades, death-loses, rarity points.

### Overlay and control window
- **Control window** (`Ctrl+Alt+C` or `≡`): live card preview, **Read now**, **Bug report**, **Hide card**; tabs General, Tartarus, Vorax, Arcana, Hotkeys and Report. Every setting applies at once and saves as you change it.
- Hotkeys rebindable: click one, press the new keys.
- Click marker: frame (`box`) or `ring`, 5 colours, 3 sizes.
- Status lights: log found / window captured / picture read.
- `Ctrl+Alt+S`: include the overlay in screenshots and recordings, or keep it out (on by default).
- Optional local browser control page (`web_page = true` in `settings.ini`, `http://127.0.0.1:51789`, localhost only).

### Bug reports
- `Ctrl+Alt+J` captures the moment in memory (game captures, the last frames, scrubbed logs, state); the control window's **Report** tab takes a note and sends one zip, or **Save as file** puts it in Downloads.
- Text is scrubbed of user names, paths, e-mails, IPs and long IDs; pictures are of the game window only.

### Automatic updates
- At start the helper checks this repo's **latest release** (on by default) and downloads a newer `tli-helper.exe` next to itself.
- The new version runs from the next start; **Restart to update** on the control window does it at once, and **Check for updates** checks now.

## Hotkeys (all rebindable)

| Default | Action |
|---|---|
| `Ctrl+Alt+O` | Show / hide the overlay |
| `Ctrl+Alt+R` | Read the screen now |
| `Ctrl+Alt+M` | Click marker on / off |
| `Ctrl+Alt+C` | Control window |
| `Ctrl+Alt+J` | Capture a bug report |
| `Ctrl+Alt+S` | Show overlay in screenshots / recordings |
| `Ctrl+Alt+↑` / `Ctrl+Alt+↓` | Arcana: move YOUR PIECE outline |
| `Ctrl+Alt+Enter` | Arcana: my piece is on this tile |
| `Ctrl+Alt+B` | Arcana: board outlines |
| `Ctrl+Alt+L` / `Ctrl+Alt+K` | Arcana: icon guide / card guide |
| `Ctrl+Alt+N` | Arcana: every tile's number |
| `Ctrl+Alt+F` | Arcana: board map (fix misreads) |

## Settings

`%APPDATA%\TLIHelper\settings.ini`, written on exit. On first start it imports the Tartarus Helper's settings if present. Every key is listed in the control window's tabs and in the `settings.ini` comments.

## Troubleshooting

- **Card says the log isn't found** — turn the log on: Esc → Account Related → Enable Log, then log in again.
- **The card never reads the screen** — play in borderless or windowed mode, not exclusive fullscreen.
- **SmartScreen / antivirus warning** — the exe is new and unsigned; pick **More info → Run anyway**. Some antivirus tools flag it because it captures the game window and listens for hotkeys.
- **A misread, odd advice or a marker in the wrong place** — press `Ctrl+Alt+J`, then `Ctrl+Alt+C` → **Report** tab, describe what went wrong and press **Send report** (or **Save as file** and share the zip).

## License

MIT — see [LICENSE](LICENSE).
