<div align="center">

# 🎮 CS2 Console Commands Cheat Sheet

One-click copy · 12 categories · Bilingual (EN / 中文) · Zero-dependency single file

**English** · [简体中文](README.zh-CN.md)

</div>

A pure static **Counter-Strike 2 console command cheat sheet**. 100+ frequently used commands organised into 12 categories — click to copy, paste into the in-game console, done. The whole project is a single `index.html`: no framework, no build step, no external dependencies.

## ✨ Features

- 📋 **One-click copy** — every command has a copy button with visual feedback
- 🗂 **12 categories** — from practice/cheats and the one-click utility combo to the pet chicken
- 🧨 **Utility practice combo** — one paste sets up noclip, infinite ammo, money and `buddha`; press **F10** to toggle flight (take off / land), so you never have to come back here for `noclip`
- 🔗 **SteamID → `connect`** — paste any text containing `[A:1:xxxx:xxxxx](xxxxxxxxxx)` (e.g. `status` output) and get a ready-to-use `connect` command
- 🌐 **Bilingual UI** — switch between 中文 / EN in the top-right corner; defaults to your browser language and remembers your choice
- 🎨 **Neumorphic UI** — Gemini-style light neumorphism, particle background and liquid-crystal pill buttons
- 📱 **Responsive** — works on desktop and mobile; over-long commands are clipped with an ellipsis instead of overlapping the divider
- 🧩 **Zero dependencies** — plain HTML / CSS / JavaScript in one file

## 🗂 Categories

| Category | What's inside |
| --- | --- |
| ⚡ Common | `status`, `bot_kick`, `mp_restartgame`, `sv_cheats`, `clear`, silencer mode |
| 🔧 Practice & cheats | `sv_cheats 1`, `buddha 1;healme 100`, `noclip`, infinite ammo, grenade trajectory, bullet impacts |
| 🧨 Utility practice combo | One-click noclip setup + `bind F10 noclip` (F10 toggles flight) |
| 🔪 Knife models | Switch between knife skins |
| 🗺️ Map switching | Practice / competitive maps, including `de_cbble`, `de_poseidon`, `de_debris`, `de_eldorado` |
| 🤖 Bot management | Add, kick, difficulty, freeze bots |
| 🎮 Match control | Restart, freeze time, round length, overtime, friendly fire, C4 timer, respawn, `mp_spectators_max` |
| 💰 Economy & items | Buy time, buy anywhere, money limit, drop settings |
| 🌐 Server & connection | `status` for server / player info, `disconnect` to leave the server |
| 🖥️ Display & HUD | `cl_draw_only_deathnotices` — keep kill feed only, hide the rest of the HUD |
| 📢 Voice | All-talk, dead talk, `sv_voiceenable` toggles, mute enemy team |
| ⚡ Other utilities | `kill`, `clear`, `kick` |
| 🐔 Pet chicken | `cl_ent_scale` to resize the chicken |

> Commands change between game updates; a few may not work in every version or on every server.

**Enable the in-game console**: `Settings → Game → Enable Developer Console → Yes`, then press `~` in game.

## 🔄 Command updates (2026-11)

Obsolete CS:GO-era commands were replaced after cross-checking against databases extracted from the current game build:

| Old (invalid) | Replacement |
| --- | --- |
| `god` | `buddha 1` (plus `healme 100` to clear the red cross) |
| `voice_enable 1/0` | `sv_voiceenable 1/0` |
| `mp_allowspectators 1` | `mp_spectators_max 9` |

Sources: `source2.wiki/Convars` (build 11228971), `csbepro.com` (build 1.41.7.6), `cs2.app`, `s2v.app/SchemaExplorer/cs2/convars`. The outdated VDC wiki link has been removed from the page.

## ⌨️ Utility combo key

The combo binds flight to **F10**: paste once, fly to your lineup spot, press F10 to land, press F10 again to fly — no need to return here for `noclip`. No other keys are touched.

**Competitive defaults combo:** a one-click command resets the full set of parameters to competitive values (freeze time 15, buy time 20, buy-anywhere off, starting money 800, max money 16000, round time 1.92 min, 24 rounds with halftime, C4 timer 40, friendly fire on, no respawn/no endless-round overrides, infinite ammo / forced regen / buddha off, `sv_cheats 0`) and restarts the round. `sv_cheats 0` is placed last, otherwise cheat-protected commands after it would be ignored. The F10 bind is left intact — press F10 to land before pasting if you are still flying. `bot_kick` has no cvar to undo; bots will not return, which is fine for a normal match.

## 🌐 Language switching

| Method | Behaviour |
| --- | --- |
| URL parameter | `?lang=en` forces English, `?lang=zh` forces Chinese — handy for sharing with players of either language |
| Top-right buttons | Click 中文 / EN; the choice is stored in `localStorage` (key `cs2_lang`) |
| Default | Follows the browser language (`navigator.language`) |

## ➕ Add your own command

Append a `cmd-row code-grid` block inside the matching `<div class="tab-content" id="...">`:

```html
<div class="cmd-row code-grid">
    <code class="cmd-code">sv_cheats 1</code>
    <span class="code-divider" aria-hidden="true"></span>
    <div class="cheat-info">
        <span class="cheat-name comment">开启作弊指令</span>
    </div>
    <span class="code-divider" aria-hidden="true"></span>
    <button class="copy-btn" data-cmd="sv_cheats 1">复制</button>
</div>
```

- `data-cmd` is what actually gets copied — keep it identical to the text inside `<code>`
- To show an English comment in English mode, add the Chinese comment as a key in the page's `DICT` map, e.g. `"开启作弊指令": "Enable cheats"`
- A new category needs both a `tab-btn` and a matching `tab-content` block

## ⚠️ Notes

- Commands marked "local / bot match only" usually require `sv_cheats 1` and do nothing on official matchmaking servers
- Using cheat commands on official servers may result in a VAC ban — use your own judgement
- Commands were collected and tested against the current CS2 build and may break after updates
- This project is not affiliated with Valve or Counter-Strike in any way

## 📄 License

MIT — free to use, modify and redistribute.
