# Sangokushi XI PK · Skills and mechanics

**三國志11 パワーアップキット · 삼국지 11 PK · Romance of the Three Kingdoms XI**

An unofficial field guide to selected gameplay changes in a fan mod for the **Japanese Steam edition** (app 628070). These rules describe the mod. Other editions and the base game may behave differently.

This repository contains documentation only. It includes no installer, game data, or playable build. English skill labels below are descriptive translations.

## New skill designs · December 13, 2026

Browse [76 officer builds in English, Japanese and Korean](OFFICERS.md) or explore the [new skill mechanics](SKILLS.md). These are design targets pending implementation and testing.

| Officer | Existing or reported setup | Planned setup |
|---|---|---|
| Zhang Fei 張飛 장비 | 闘神・連戦 | 闘神・連戦・**百錬** |
| Yan Liang 顔良 안량 | 威風 | 威風・**騎将** |
| Yang Yi 楊儀 양의 | 強行 | 強行・**落石・運搬** |
| Lü Meng 呂蒙 여몽 | 心攻・抗槍 | 心攻・抗槍・**阿蒙・機略** |
| Guo Jia 郭嘉 곽가 | 鬼謀・慎重 | 鬼謀・**洞察** |
| Zhang Liao 張遼 장료 | 威風・抗槍 | 威風・抗槍・**堅守・説得** |

**What happens when Zhang Fei falls for a trick?** With 百錬, a successful enemy stratagem teaches him something even while he suffers its effects. Three ordinary hits and one critical hit would earn him 100 Intelligence EXP.

## How to read an officer's skills

The headline skill can hide part of the build. Open the full skill description to see the additional effects. For example, Zhang Fei still displays 闘神, but the mod also gives him 連戦.

| Officer | Japanese | Korean | Displayed skill | Additional skills |
| --- | --- | --- | --- | --- |
| Guan Yu | 関羽 | 관우 | 神将 | 威風 |
| Huang Gai | 黄蓋 | 황개 | 火攻 | 水将 · 焔衝 |
| Zhang Fei | 張飛 | 장비 | 闘神 | 連戦 |
| Zhao Yun | 趙雲 | 조운 | 槍神 | 洞察 · 不屈 · 抗槍 |
| Liu Bei | 劉備 | 유비 | 仁政 | 遁走 · 怒髪 |
| Lü Bu | 呂布 | 여포 | 飛将 | 不屈 · 強行 · 怒髪 · 抗槍 |

## Two interactions to test

### 焔衝 · Fiery ram

When Huang Gai lands a naval ram, the target becomes confused. If it survives, its tile also catches fire for one tick. Ramming a target on a burning tile leaves the existing fire timer unchanged.

To isolate the fire effect, compare successful rams on clear and burning tiles. Record the remaining fire duration before and after each hit.

### 怒髪 · Fury

Liu Bei and Lü Bu both gain **15 morale** when an enemy tactic succeeds against their unit and the normal activation checks pass. Area tactics qualify too.

Start below the morale cap so the whole gain is visible. Compare a direct hit with a hit on a secondary unit inside an area effect. Track morale separately from damage taken.

## Balance reference

| System | Mod rule |
| --- | --- |
| Training and patrol | Multiply the normal gain by 1.5. |
| Search | Double the item discovery roll, including in cities with a Black Market. This does not guarantee a find. |
| Gifts | Pay 500 gold normally or 250 with a Diplomacy Office. |
| Joint attacks | Offers start at 500 gold. Each gold piece counts twice toward acceptance. |
| Equipment | Weapons raise Strength, horses raise Leadership, and books raise Intelligence or Politics. |
| Troop capacity | Multipliers range from 1.3× for ordinary officers to 2× for rulers. |

## Comparing results

For a correction, open an issue with the edition, language, difficulty, officer, action, and expected and observed values. Include the original skill name where possible. Keep saves, game files, logs, and personal paths off the issue tracker.
