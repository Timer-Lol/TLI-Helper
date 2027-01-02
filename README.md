<div align="center">

# TLI Helper

**The best next move for Torchlight: Infinite's minigames, shown right over the game.**

One overlay for **Tartarus**, **Vorax (Surgical Preparation)**, **Arcana (the tarot board)** and **Mistville**.<br>
Open a minigame and the card switches to it by itself.

**Built on real game data.** The rates come from the game's own files, or from recorded runs where the files don't say, and are checked against what really happens in the game. [See the numbers](#how-its-tested).

**It only advises.** You make every click yourself.

[![Latest release](https://img.shields.io/github/v/release/Timer-Lol/TLI-Helper?label=release&color=e8702a)](https://github.com/Timer-Lol/TLI-Helper/releases/latest)
![Windows 10 and 11, 64-bit](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-2b6cb0)

### [⬇ Download TLI Helper](https://github.com/Timer-Lol/TLI-Helper/releases/latest)

Pick the **Setup** file to install it (no admin rights needed), or the **portable** zip to run it from any folder.

[![VirusTotal, setup 1.2.0: 0 of 70 scanners flagged it](https://img.shields.io/badge/VirusTotal%20%C2%B7%20Setup%201.2.0-0%20of%2070%20flagged-2ea44f?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/b1c2d5752fcd8c8aceb576bf3aa52077ef7f1259ac7ed719c70a800936ed30c8/detection)
[![VirusTotal, portable zip 1.2.0: 0 of 68 scanners flagged it](https://img.shields.io/badge/VirusTotal%20%C2%B7%20Portable%201.2.0-0%20of%2068%20flagged-2ea44f?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/a39524330e3ddf2d8f27f081b8b56bb576add768c0f159db3b74229842b9dfb9/detection)

[Quick start](#quick-start) · [What it does](#what-it-does) · [How it's tested](#how-its-tested) · [Hotkeys](#hotkeys) · [Troubleshooting](#troubleshooting) · [Report a bug](#report-a-bug) · [Privacy](#what-it-reads-and-sends) · [Credits](#credits)

<img src="screenshots/helper-window.png" width="460" alt="TLI Helper's window during Mistville: what to buy from the Trader and your minigame scores on the left, settings in tabs on the right">

</div>

## Quick start

1. **Turn on the game's log, once.** In the game: **Esc → Account Related → Enable Log**, then log in again.
2. **Play in borderless or windowed mode.** Exclusive fullscreen can't be captured.
3. **[Download the helper](https://github.com/Timer-Lol/TLI-Helper/releases/latest).** Run `TLI-Helper-Setup-….exe`, or unzip `TLI-Helper-…-portable.zip` and keep its files together.
4. **Start TLI Helper** and open a minigame.

The three lights at the bottom of the card tell you it's working:

| Light | Green means |
|---|---|
| **log** | the game's log was found |
| **game** | the game window can be captured |
| **reader** | the last picture was read |

> [!NOTE]
> The helper isn't code-signed, so Windows may say *"Windows protected your PC"*. Click **More info → Run anyway**. Only download it from this page.

## What it does

| Minigame | What you get |
|---|---|
| **Tartarus** | The best cell to open, the alternatives with their expected Chromatics, and a marker on the board |
| **Vorax** | The card to play and where, aimed at the score you set, with your instruments tracked |
| **Arcana** | The tile to move to or the card to play, marked on the board, worked out again after every move |
| **Mistville** | The next move in a banner above the board, the Cells framed and named, what to take, buy or upgrade, and your odds of finishing the run |

<table>
<tr>
<td width="50%" align="center"><b>Tartarus</b><br><img src="screenshots/tartarus.jpg" width="380" alt="Tartarus: the card says Go to Cell 9 with the alternatives and their scores, and a ring marks Cell 9 on the board"></td>
<td width="50%" align="center"><b>Arcana</b><br><img src="screenshots/arcana-go.jpg" width="380" alt="An Arcana board with every tile numbered: GO on tile 27, USE DIE on the refill die, YOUR PIECE outlined in cyan"></td>
</tr>
<tr>
<td width="50%" align="center"><b>Mistville</b><br><img src="screenshots/mistville-trader.jpg" width="380" alt="Mistville in the game at a Trader: the banner and the card both say Buy Filth Eater's Wages for 120 Coins, and the card says which other offers to skip"></td>
<td width="50%" align="center"><b>Vorax</b><br><img src="screenshots/vorax-card.png" width="250" alt="The card during Vorax: the best move, its alternatives, and the log, game and reader lights"></td>
</tr>
</table>

<sub>Click a picture to see it bigger. The Arcana one was taken with the standalone <a href="https://github.com/Timer-Lol/Arcana-Helper">Arcana Helper</a>; TLI Helper draws the same marks, with its own card beside them.</sub>

**Light on your PC.** It's written in Rust. Over half an hour next to the game it used under 1% of the processor (Ryzen 7 7800X3D) and about 125 MB of memory. It only works harder for a moment while it looks for the best move.

**No data collection.** The helper sends nothing about you or your game unless you press **Send report** yourself. [What it reads and sends](#what-it-reads-and-sends).

<details>
<summary><b>Tartarus</b></summary>

- Reads the board, works out the best move and marks it.
- **Thinking** (Tartarus tab): **Quick** (default), **Normal** or **Deep**. More thinking is a little better and slower.
- When several Warden's Treasures come in a row, give the board a moment between picks.

</details>

<details>
<summary><b>Vorax (Surgical Preparation)</b></summary>

- Reads your hand and the board, and follows your instruments.
- **Score to aim for:** 860,000 by default, up to 1,100,000.
- **Thinking:** **Fast**, **Thorough** (default) or **Deep**.
- **Race build:** Pest, Bone Sentry, Agito or Aemberon. Choose whether to prefer that build's instruments or always take them.

</details>

<details>
<summary><b>Arcana (the tarot board)</b></summary>

- Marks drawn over the game: every tile's number, **GO** on the tile to move to, a frame around the card or refill die to play, and the tiles it hasn't read yet.
- **Something misread?** Press `Ctrl+Alt+F` (or **Fix** on the card) for the board map. Tap a tile, your life, the die, a chest or a card, say what it really is, and the move is worked out again.
- **Opened a board that's already under way?** Move the YOUR PIECE outline to your tile with `Ctrl+Alt+↑` / `Ctrl+Alt+↓`, then press `Ctrl+Alt+Enter`.
- An icon guide (`Ctrl+Alt+L`) and a card guide (`Ctrl+Alt+K`).
- The marks need Windows 10 version 2004 or newer.

<img src="screenshots/arcana-play.jpg" width="440" alt="Later on an Arcana board: PLAY over the upgrade card to use, with the tile numbers and gold outlines on the board">

<sub>Later in a board: **PLAY** marks the card to use. A number in a gold circle is a tile that hasn't been read yet.</sub>

**Only play Arcana?** The standalone [Arcana Helper](https://github.com/Timer-Lol/Arcana-Helper/releases/latest) is a separate app with its own window and a **Practice** mode that plays random boards without the game. You don't need it to use TLI Helper.

</details>

<details>
<summary><b>Mistville</b></summary>

- Follows the whole run from the game's log, so nothing has to be read from the screen.
- A banner above the board says what to do next: which Cell to click, what to pick, buy, eat or upgrade.
- On the board, **yellow** is the Cell to click, **green** is still to use and **red** is a Bad Omen Stele to remove. Cells seen through the fog get their names, and the small numbers are the Cells planned after the yellow one.
- The card closes to one line with the day, Sanity, Coins and your odds. Its **+** opens it.
- On the last days it plays every move out to the end before it answers, for up to two seconds. A first answer shows right away.
- **Started it in the middle of a run?** It looks for the run's beginning in the log, also from before a game restart.
- **Frames beside the Cells they mean?** Move or resize them on the **Mistville** tab. You can switch each part off there too.
- The banner and frames need Windows 10 version 2004 or newer. On older Windows the card says it all.

<img src="screenshots/mistville-overlay.png" width="300" alt="The Mistville overlay on a recorded day 15, shown without the game behind it: the banner says Explore row 3, col 3 (Food), that Cell has a yellow frame with CLICK, a Cell still to use has a green frame, and the other Cells have their names and the order planned next">

<sub>The marks on a recorded day 15, shown without the game behind them.</sub>

</details>

## How it's tested

The rules, items and odds come from the game's own data files wherever they hold them, and from recorded runs where they don't. Each minigame is rebuilt from that as a simulator, and the solver plays full runs in it, thousands of them in the bigger tests.

<img src="screenshots/thinking-ahead.png" width="500" alt="Bar charts from simulated runs. Tartarus: 5.6 Chromatics a run without look-ahead, 7.1 with it. Vorax: 35% of runs reach 860,000 without look-ahead, 61% on Thorough. Arcana: 37 chest points a board on Quick, 43 on Normal, 48 on Deep.">

In Mistville, what you bring along changes your odds a lot:

<img src="screenshots/mistville-supplies.png" width="500" alt="Bar chart of simulated Mistville runs that finish day 15: no supplies 46.1% (54.7% with a level 5 pet), Lunch Box 51.7% (60.6%), Relic Pouch 55.6% (63.5%), both supplies 61.5% (69.1%).">

What it reads and predicts is also compared with what really happened in the game. What it read from the screen was right at least 95% of the time in every check.

<details>
<summary><b>The full numbers</b></summary>

<img src="screenshots/real-game-checks.png" width="500" alt="Bar charts of how often it was right on real runs. Vorax: which step it is 100%, cards on offer 95%, instruments held 97%. Arcana: tiles it was sure of 98%, chests 99.7%, where a move lands 99.3%. Mistville: moves the rules explain 98%.">

**Simulated runs.** ± is the margin of error. In Tartarus, Vorax and Arcana, all players got the same boards.

| Minigame | Player | Result | Runs |
|---|---|---|---|
| Tartarus | No look-ahead | 5.63 Chromatics a run | 120 |
| Tartarus | With look-ahead (960 play-outs a move) | **7.11 ±0.49** Chromatics a run | 120 |
| Vorax | No look-ahead | 34.6% ±1.2 reach 860,000, median 670,000 | 5,784 |
| Vorax | Fast | 60.9% reach 860,000, median 960,000 | 5,784 |
| Vorax | Thorough (default) | **61.3% ±1.3** reach 860,000, median 960,000 | 5,784 |
| Vorax | Deep | 61.5% ±1.3 reach 860,000, median 965,000 | 5,784 |
| Arcana | Quick | 37.4 points, a rainbow chest on 46% of boards | 5,845 |
| Arcana | Normal | 43.3 points, a rainbow chest on 53% of boards | 5,845 |
| Arcana | Deep | **47.9** points, a rainbow chest on 58% of boards | 5,845 |
| Mistville | No supplies | 46.1% finish day 15 (54.7% with a level 5 pet) | 10,000 |
| Mistville | Lunch Box | 51.7% (60.6%) | 10,000 |
| Mistville | Relic Pouch | 55.6% (63.5%) | 10,000 |
| Mistville | Both supplies | **61.5%** (69.1%) | 10,000 |

Arcana's points in this test: purple chest 1, gold 4, red 10, rainbow 25. Mistville's runs were played without the last days' play-outs.

**Against the real game.**

| Minigame | What was checked | Right |
|---|---|---|
| Vorax | Which step a picture shows | 245 of 245 |
| Vorax | Each card on offer | 708 of 743 |
| Vorax | Each instrument held | 340 of 352 |
| Arcana | Tiles the reader was sure of | 274 of 280 |
| Arcana | Collected chests | 378 of 379 |
| Arcana | The tile a move lands on | 140 of 141 |
| Mistville | Recorded moves the rules can explain | 3,353 of 3,427 |

**What these numbers don't say.** The first table is simulated play, so your own runs will vary, and a rule the simulator has wrong would shift it. Vorax gets the strictest check: given 300 tries at a recorded round, does the simulator land on *exactly* the board the game produced? Rounds are random, so even perfect rules would manage only about 83%. Version 1.1.3 manages 79.8% on 11,143 cleanly read rounds. That is up from 78.5%, after one wrong rule was fixed: the order in which instruments set each other off. The fix made no measurable difference to how often simulated runs reach 860,000. The other 8,589 recorded rounds were misread or unclear, so they aren't counted.

</details>

## The card and the control window

**The card** sits top-right. Drag it anywhere, and use `Ctrl` + mouse wheel over it to change its opacity.

| Button | Does |
|---|---|
| ↻ | reads the screen now |
| `≡` | opens the control window |
| `–` | collapses the card to a thin bar |
| `×` | quits the helper |

**The control window** (`Ctrl+Alt+C`) holds every everyday setting, in tabs: General, Tartarus, Vorax, Arcana, Board, Mistville, Hotkeys and Report. Changes apply and save as you make them. Closing the window only hides it.

## Hotkeys

Change any of them on the **Hotkeys** tab: click one, then press the new keys.

| Keys | Action |
|---|---|
| `Ctrl+Alt+O` | Show or hide the card |
| `Ctrl+Alt+R` | Read the screen now |
| `Ctrl+Alt+M` | Click marker on or off |
| `Ctrl+Alt+C` | Open the control window |
| `Ctrl+Alt+J` | Capture a bug report |
| `Ctrl+Alt+S` | Show the card in screenshots and recordings, or keep it out |

<details>
<summary><b>Arcana hotkeys</b></summary>

| Keys | Action |
|---|---|
| `Ctrl+Alt+F` | Board map: fix a misread |
| `Ctrl+Alt+↑` / `Ctrl+Alt+↓` | Move the YOUR PIECE outline a tile |
| `Ctrl+Alt+Enter` | "My piece is on this tile" |
| `Ctrl+Alt+N` | Every tile's number |
| `Ctrl+Alt+B` | Board outlines |
| `Ctrl+Alt+L` | Icon guide |
| `Ctrl+Alt+K` | Card guide |

</details>

## Troubleshooting

| Problem | Fix |
|---|---|
| **The log light isn't green** | Turn the log on (**Esc → Account Related → Enable Log**) and log in again. Still not found? Pick `UE_game.log` yourself with **General → Browse…**, then restart the helper. |
| **The card never reads the screen** | Switch the game to borderless or windowed mode. |
| **The card disappeared** | By default it shows only while the game is in front. Click the game, or press `Ctrl+Alt+O`. |
| **A hotkey does nothing** | Another program may be using it. Set a different one on the **Hotkeys** tab. |
| **Windows or antivirus warns about the helper** | Get the [latest version](https://github.com/Timer-Lol/TLI-Helper/releases/latest): Microsoft Defender wrongly flagged 1.1.2 and 1.1.3. The helper is unsigned, captures the game window and listens for hotkeys, which some antivirus programs flag. If the latest version is flagged too, [open an issue](https://github.com/Timer-Lol/TLI-Helper/issues/new/choose) with the file and the antivirus name. |
| **It says `tli-assets.bin` is missing** | That's the helper's data file. Keep it in the same folder as `tli-helper.exe`. If it's gone, the helper downloads it again at start, or you can run the setup again. |
| **The advice or a marker looks wrong** | [Send a bug report](#report-a-bug) while it's on screen. |

## Report a bug

The helper can send everything needed to find the problem:

1. Press `Ctrl+Alt+J` **while the problem is on screen**. That moment is captured.
2. Open the control window (`Ctrl+Alt+C`) and go to the **Report** tab.
3. Say in a line what went wrong and press **Send report**.

If sending fails, the report is saved as a zip in your Downloads folder instead.

For ideas, or if the helper won't start at all, [open an issue](https://github.com/Timer-Lol/TLI-Helper/issues/new/choose).

## What it reads and sends

**It doesn't collect your data.** There is no account, no usage tracking and nothing sent in the background about you or your game.

**Reads:** pictures of the game window, and the game's log (`UE_game.log`).

**Never:** clicks, types, reads the game's memory or changes the game's files.

**Goes online only for:**

- **Updates.** At start it asks GitHub whether there is a newer version. It downloads one only when you click **Update**. Turn the check off with **General → Look for new versions at start**. If its data file `tli-assets.bin` is missing, it downloads that from GitHub too.
- **Bug reports,** and only when you press **Send report**. A report holds your note and name (if you gave one), pictures of the game window, the log's lines about the minigames, the helper's own timeline and its settings. Windows user and PC names, user folders, e-mail and IP addresses and long ID numbers are removed from the text the helper collects. Your note is sent as you wrote it, and the pictures show whatever is in the game window.

## Questions

<details>
<summary><b>How do I update?</b></summary>

The helper tells you when a new version is out. Click **Update** in its window, then **Restart to update**, or just open it again later.

Versions before 1.2.0 download the new one by themselves and switch to it the next time you open them. The first start then takes a little longer, because the helper also downloads its data file.

</details>

<details>
<summary><b>Is this official? Can I get in trouble for using it?</b></summary>

It's a fan-made tool, not affiliated with or endorsed by the game's makers. Nobody here can promise how they see it, so use it at your own judgement.

</details>

<details>
<summary><b>Where are my settings?</b></summary>

`%APPDATA%\TLIHelper\settings.ini`. A few extra options are only in that file, each with a comment. Quit the helper before editing it.

</details>

<details>
<summary><b>How do I remove it?</b></summary>

Quit the helper first.

- **Installed with the setup:** remove **TLI Helper** in Windows under **Settings → Apps**.
- **Portable:** delete `tli-helper.exe` and `tli-assets.bin`, and any `.old` or `.new` files beside them.

Your settings and statistics stay in `%APPDATA%\TLIHelper` until you delete that folder.

</details>

<details>
<summary><b>Where is the source code?</b></summary>

This repo holds the releases and this guide. The source code isn't published here.

</details>

## Credits

**Mistville**

- **[mas0ny11](https://www.youtube.com/@mas0ny11)**: helped provide information on the overall minigame logic, and contributed logs.

**Arcana solver**

- **Arcasti** ([tli-warden](https://github.com/arcasti/tli-warden)): helped with the solver.
- **Sif** ([tli-tools](https://github.com/WolfDan/tli-tools)): helped with the in-game textures and data.
- **Members of Ruetoo's Community:**
  - **Therapist**: a big contribution to fine-tuning the logic.
  - **LobsterKite**, **Forszaken**, **Hasoon**: suggestions for the logic.
  - **Radiar**, **BATMAN**: provided normal and special boards.

---

<div align="center">
<sub>Vibe coded by Timer · <a href="https://github.com/Timer-Lol/TLI-Helper/releases">All releases</a> · © Timer, all rights reserved · <a href="LICENSE">License</a></sub>
</div>
