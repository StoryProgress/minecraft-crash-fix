<div align="center">
<h1>Minecraft Crash Fix</h1>
<p><strong>Offline toolkit - minecraft crash fix</strong></p>
<p>Forge and Fabric crash reports, read line by line, with a fix you can act on.</p>

<a href="https://storyprogress.github.io/minecraft-crash-fix/#download"><img src="https://img.shields.io/badge/get-the%20build-7d6a3a?style=flat-square" alt="Get the build"></a>
<a href="https://storyprogress.github.io/minecraft-crash-fix/"><img src="https://img.shields.io/badge/landing-page-7d6a3a?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-7d6a3a?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-7d6a3a?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://storyprogress.github.io/minecraft-crash-fix/"><img src="assets/hero.svg" alt="Minecraft Crash Fix panel preview" width="920"></a>
</div>

## In one screen

The scope of Minecraft Crash Fix is deliberately narrow: **minecraft crash fix**, offline, on a normal Windows desktop. There is no launcher and no dashboard - just the panel and the profiles it stores locally.

## What ships in the box

| Feature | What it does |
|---|---|
| **Crash report reader** | Open the report from the session that failed and the analyzer walks the stack trace top down, marking the first mod frame instead of the last line that scrolled past. |
| **Mod conflict detection** | Two mods editing the same block, item or mixin show up as a pair, with the overlapping class named and a suggested removal order so you know which one to drop first. |
| **Missing dependency check** | When a mod loads before its library, the report says so indirectly. The check lists the dependency that never arrived and the mod that declared it. |
| **Forge and Fabric compatibility** | Forge reports, Fabric reports and the mixin traces behind either are read with their own rules, so a Fabric loader mismatch is not mistaken for a Forge mod loading error. |
| **Config backup** | Before any suggested change is written, the affected config is copied aside under a dated name, so a fix that makes things worse can be undone from the same screen. |
| **Plain-language fix list** | The result is an ordered list: what broke, which mod caused it, what to change, and what to expect after the next launch. No stack trace reading required. |

## Design choices

The brief was short: cover one query well, keep the file count low, and explain every switch in plain words. Everything that did not fit that brief was left out.

- **Small surface.** One window, one build, no bundled extras.
- **Plain files.** Profiles are stored where you can back them up yourself.
- **Focused scope.** Six features, one purpose, no filler tabs.

## Using it

1. **Point it at the report.** Open the crash report from the failed launch, or paste its text. The analyzer scans it as soon as it arrives.
2. **Read the flagged mods.** Conflicts, missing dependencies and loader mismatches appear as separate entries with the mod names and the lines that produced them.
3. **Apply the fix, keep the backup.** Work down the fix list, restart the game, then compare against the config backup if the next launch still fails.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## Download

Get it from [https://storyprogress.github.io/minecraft-crash-fix/](https://storyprogress.github.io/minecraft-crash-fix/). The page links the current archive directly, no registration step in between, and it is refreshed whenever 1.0.0 changes.

Windows may ask for elevation once, when the app writes its settings folder for the first time. Decline and it still runs, it just cannot save.

## Usage notes

- Use the analyzer on your own crash reports; reading another player's logs needs their permission first.
- The tool explains and suggests. It does not modify mods, loader versions or game files on its own.
- Keep the config backup until the game launches cleanly twice; a fix can hide a second, later failure.
- Send bugs to the mod authors with the same crash report; the analyzer points at the problem, it does not replace their support.
- Test any change on a single-player world before touching a server that other players are using.

Use it in offline and single-player modes only. The tool has no path to other players, no server access and no way to skip ownership checks.

## Environment

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A few hundred megabytes for the build and saved entries |
| Runtime | No separate runtime or subscription |

## Asked often

<details>
<summary>Can it tell me which mod crashed Minecraft?</summary>

Usually yes, if a mod frame sits near the top of the trace. When the crash comes from vanilla code or the loader itself, the report names the loader and the analyzer says so.
</details>
<details>
<summary>Does it work with both Forge and Fabric?</summary>

Both are read, along with the mixin traces Fabric produces and the mod loading errors Forge prints. The rules differ per loader, so the same line is not read the same way on both.
</details>
<details>
<summary>What if the crash report is empty or very short?</summary>

Some crashes end before the report is written. Paste the launcher output instead; the analyzer reads the last mod loaded and any error line that came before the exit. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>Does it change my mods automatically?</summary>

No. Every change is listed for you to make. Config backups are the only thing the tool writes, and they exist so you can step back. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>Will it fix a crash caused by a mixin conflict?</summary>

It names the two mods whose mixins overlap and suggests which one to remove or downgrade. Whether the mixin itself is faulty is a question for the mod authors. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>Do I need to launch the game through the analyzer?</summary>

No. Start Minecraft the way you normally do, let it crash, then hand the report over. The analyzer only reads the result of that launch. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>

## Independence

Minecraft Crash Fix is an independent project. It is not affiliated with, endorsed by, or sponsored by any game publisher. Game names and trademarks belong to their respective owners. Use the utility in the modes the game allows and keep a backup of your configuration before changing anything.

<sub>Version 1.0.0 · 2026 · MIT License</sub>
