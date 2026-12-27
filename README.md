# Wartales Korean Translation Fix (v3.6.1)

**English** · [한국어](README.ko.md)

An unofficial patch that fixes **mistranslations, untranslated text, non-standard notation and particle (josa) errors** in the Korean localization of Wartales.

## Install / Download

1. Download the latest `korean-fix.zip` from this repository's **Releases**.
2. Run **WTMM** (Wartales Mod Manager) and put the zip into WTMM's `mods` folder (drag & drop also works).
3. Tick this mod in the list and press **Apply Changes**.
4. To revert, untick the mod in WTMM and press **Apply Changes**.

> **Requires**: WTMM launcher · **Wartales v1.0.49997** (Knights of Fardensa) · package `korean-fix.zip` (v3.6.1, id `legbreaker.ko-fix3`, author `legbreaker`)

## What this mod is

| Item | Detail |
|---|---|
| Game | Wartales (Shiro Games) v1.0.49997 (Knights of Fardensa) |
| Targets | `lang/export_ko.xml`, `lang/texts_ko.xml` and `data.cdb` inside `res.pak` |
| Scale | `export_ko.xml` **1046 nodes** · `texts_ko.xml` **35 nodes** · `data.cdb` **10 skills** |
| Method | JACKOB `xmlMerge` (export/texts) + `cdbPatch` (data.cdb) — does not overwrite the game files, only replaces the **changed nodes** |
| Requires | **WTMM** (latest recommended) |
| Updated | 2026-12-27 (v3.6.1) |

## What it fixes

Below is **everything that changed as of v3.6.1**. The *Before* column is the original game text, *After* is with this mod applied.
Before/After values are the actual Korean strings.

> Note: the *Before* column is the game text verbatim. Even where the original left a bracket-style particle like `을(를)`/`이(가)` after a `[token]`, the mod's tool computes the batchim of the token's **display name** and locks in the single correct particle, so the *After* (in-game) side always reads cleanly as `[token]을`/`[token]가`. (Only markers after runtime-variable spots — `::name::` placeholders, `<skill>…</skill>` tags — are kept as-is.)

| Category | Items |
|---|---:|
| Automatic particle correction | 494 spots / 135 tokens |
| Terminology & naming | 200 |
| Proper nouns & notation | 35 |
| Item / skill / status names | 66 |
| Other mistranslations & sentence fixes | 278 |
| Untranslated text & clarifications | 8 |
| UI strings | 26 |
| Spacing fixes | 8 |
| Codex (lore documents) re-translation | 28 |

### 1. Automatic particle correction — 494 spots / 135 tokens

Korean particles that follow `[token]` placeholders (이/가 · 을/를 · 은/는 · 과/와) did not agree with the final consonant of the substituted name,
producing errors such as `받은 피해이` or `치명타을`. This mod reads the actual display name of each token and computes the correct particle,
so no token or case family is missed.

| Token | Display name | Fixes |
|---|---|---:|
| `DamageBonusPercent` | 피해 | 122 |
| `DamageTakenPercent` | 받은 피해 | 40 |
| `CritHitPercent` | 치명타 | 27 |
| `CritHitDamageBonusPercent` | 치명 피해 | 27 |
| `DamageReducePercent` | 받은 피해 | 24 |
| `Armor` | 갑옷 / 기본 갑옷 | 14 |
| `Fief_Currency_Power / _Money` | 위력 / 영지 통화 | 8 / 8 |
| `Momentum` | 기세 | 6 |
| `Fief_Val_Happy` | 행복도 | 6 |
| `Loaded` | 장전함 | 5 |
| `Movement` | 이동 | 5 |
| `BeastInfluence` | 영향력 아래 | 5 |
| (외 나머지) | | |
| **합계 135 토큰** | | **494** |

It also fixed **202** literal `이(가)` / `을(를)` occurrences that were hard-coded after tokens.

### 2. Terminology & naming

Concepts that were rendered inconsistently or too literally were unified.

#### Outlaw — 범법자 → 무법자 — 45

The English term 'Outlaw' was rendered as 범법자; unified to the standard 무법자. (party names, prisons, bounties, etc.)

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `item/LightHelmetLegendaryPit2/desc` | 심문단에서 오랜 경력을 쌓은 외눈의 포샤는 범법자가 되어 마침내 방화꾼으로서의 잠재력을 모두 표출할 수 있었습니다 포샤의 머리쓰개는 베르트루즈 암시장에서 유물로 여겨집니다. | 심문단에서 오랜 경력을 쌓은 외눈의 포샤는 무법자가 되어 마침내 방화꾼으로서의 잠재력을 모두 표출할 수 있었습니다. 포샤의 머리쓰개는 베르트루즈 암시장에서 유물로 여겨집니다. |
| 2 | `element/S1CriminalPath1Leader/dialog/Next2/text` | 다섯 왕국에서 가장 힘 있는 범법자를 협박할 수도 있었는데 그렇게 하지 않았죠! 나를 더러운 감옥에 넣고 케케묵은 빵과 물만 주었어요... 이런 굴욕은 더는 단 한 순간도 참지 않겠어요! 이 돼지우리 같은 주에서 내가 누군지 똑똑히 알았을 거예요! 누구든 날 보기만 해도 벌벌 떠는 순간이 올 때까지 틸트렌을 떠나지 않겠어요! | 다섯 왕국에서 가장 힘 있는 무법자를 협박할 수도 있었는데 그렇게 하지 않았죠! 나를 더러운 감옥에 넣고 케케묵은 빵과 물만 주었어요... 이런 굴욕은 더는 단 한 순간도 참지 않겠어요! 이 돼지우리 같은 주에서 내가 누군지 똑똑히 알았을 거예요! 누구든 날 보기만 해도 벌벌 떠는 순간이 올 때까지 틸트렌을 떠나지 않겠어요! |
| 3 | `element/E3FireSmugglersLeaderClone/dialog/Fire2/text` | 산 사람은 남자였어. 색이 없는 갑옷을 입고 이산드린 억양이 아주 강했지. 처음엔 탈영병이나 폭도라고 생각했는데, 물건값을 전부 다 그 자리에서 내더라고! 그렇게 현금을 많이 들고 다니는 범법자가 많지는 않아! | 산 사람은 남자였어. 색이 없는 갑옷을 입고 이산드린 억양이 아주 강했지. 처음엔 탈영병이나 폭도라고 생각했는데, 물건값을 전부 다 그 자리에서 내더라고! 그렇게 현금을 많이 들고 다니는 무법자가 많지는 않아! |
| 4 | `element/IR1FiefRuinsAlvrick/dialog/Next1/text` | 이 요새는 지금은 그저 폐허에 불과하지만, 조금만 노력한다면 번영하는 왕국의 심장부가 될 것이다. 우리 강도단과 범법자가 우리만의 법을 만들 수 있는 &lt;b&gt;영지&lt;/b&gt;는, 시장이나 중개인이나 장군과는 거리가 먼 곳이지. | 이 요새는 지금은 그저 폐허에 불과하지만, 조금만 노력한다면 번영하는 왕국의 심장부가 될 것이다. 우리 강도단과 무법자가 우리만의 법을 만들 수 있는 &lt;b&gt;영지&lt;/b&gt;는, 시장이나 중개인이나 장군과는 거리가 먼 곳이지. |
| 5 | `item/BeltAccOutlawsBook/desc` | 거친 흉터 티발드가 죽기 불과 몇 년 전에 쓴 것으로, 범법자의 삶을 동경하는 농민들에게 실용적인 지침이 되는 책입니다. 탈출 기법부터 선술집 난투 기술까지 온갖 꼼수와 비법이 가득 담겨 있습니다. | 거친 흉터 티발드가 죽기 불과 몇 년 전에 쓴 것으로, 무법자의 삶을 동경하는 농민들에게 실용적인 지침이 되는 책입니다. 탈출 기법부터 선술집 난투 기술까지 온갖 꼼수와 비법이 가득 담겨 있습니다. |
| 6 | `element/E3PrisonGuardian/dialog/Start/text` | 도시 안에서는 온갖 일이 벌어지니까, 우리에게 데려올 &lt;b&gt;범법자&lt;/b&gt;가 부족할 일은 없을 거다! 우리 아름다운 도시에서 평화를 유지하는 데 도움을 주는 사람에게는 경비대가 후하게 보상한다는 사실을 알아 둬라. | 도시 안에서는 온갖 일이 벌어지니까, 우리에게 데려올 &lt;b&gt;무법자&lt;/b&gt;가 부족할 일은 없을 거다! 우리 아름다운 도시에서 평화를 유지하는 데 도움을 주는 사람에게는 경비대가 후하게 보상한다는 사실을 알아 둬라. |
| 7 | `item/MediumHelmetLegendaryPit2/desc` | 이 투구의 이름은 이전 소유자이자, 거의 모든 공범을 배신한 후 자다가 공범에게 목을 베인 유명한 범법자 브루틸의 이름에서 따왔습니다. | 이 투구의 이름은 이전 소유자이자, 거의 모든 공범을 배신한 후 자다가 공범에게 목을 베인 유명한 무법자 브루틸의 이름에서 따왔습니다. |
| 8 | `confessions/ConfessionCleanceIsProud/data/line0/introDialog/line0/text` | [MX]이 용병대는 생각보다 미개하지 않군요. 범법자들에게서 저 무고한 사람들을 지켜낸 방식을 보니, 진짜로 존경심마저 든다고나 할까요. | [MX]이 용병대는 생각보다 미개하지 않군요. 무법자들에게서 저 무고한 사람들을 지켜낸 방식을 보니, 진짜로 존경심마저 든다고나 할까요. |
| 9 | `element/G2PrisonGuardian2/dialog/Start/text` | 두려워할 건 아무것도 없습니다. 전부 잘 관리되고 있습니다. 이 감옥은 &lt;inf&gt;범법자&lt;/inf&gt;를 수용하여 도망치지 못하도록 관리합니다. | 두려워할 건 아무것도 없습니다. 전부 잘 관리되고 있습니다. 이 감옥은 &lt;inf&gt;무법자&lt;/inf&gt;를 수용하여 도망치지 못하도록 관리합니다. |
| 10 | `item/BeltAccStitchKit/desc` | 범법자들은 상처를 꿰매는 데 평범한 리넨 실을 쓰지만, 경험 많은 싸움꾼들은 창자실만 한 게 없다는 사실을 잘 압니다. | 무법자들은 상처를 꿰매는 데 평범한 리넨 실을 쓰지만, 경험 많은 싸움꾼들은 창자실만 한 게 없다는 사실을 잘 압니다. |
| 11 | `element/PrisonGuardian/dialog/Start/text` | 시장은 지역 내에서 붙잡힌 &lt;inf&gt;범법자&lt;/inf&gt;마다 보상을 주시죠. 여러분도 현상금 사냥에 나서 보세요. | 시장은 지역 내에서 붙잡힌 &lt;inf&gt;무법자&lt;/inf&gt;마다 보상을 주시죠. 여러분도 현상금 사냥에 나서 보세요. |
| 12 | `fiefEvent/Fief_Event34/desc` | 도박장 덕분에 범법자들이 합의에 도달했고, 경쟁 폭력단끼리 끊임없이 죽고 죽이던 일도 멈췄습니다. | 도박장 덕분에 무법자들이 합의에 도달했고, 경쟁 폭력단끼리 끊임없이 죽고 죽이던 일도 멈췄습니다. |
| 13 | `item/Axe2HUncoOutlaws/desc` | 강도단이든 습격자든 모두의 총애를 받는 거대 돼지 철도끼는 범법자들 사이에선 선망의 대상 그 자체로 여겨집니다. | 강도단이든 습격자든 모두의 총애를 받는 거대 돼지 철도끼는 무법자들 사이에선 선망의 대상 그 자체로 여겨집니다. |
| 14 | `bonus/KrownsUnitKilledOutlawsAllies/desc` | 범법자와 함께 싸우는 동안 처치한 유닛 하나당 ::value::크라운이 추가됩니다. | 무법자와 함께 싸우는 동안 처치한 유닛 하나당 ::value::크라운이 추가됩니다. |
| 15 | `element/G1PrisonGuardian1/dialog/Start/text` | 누구든 &lt;inf&gt;범법자&lt;/inf&gt;를 데려오면 보상을 받습니다. 보시다시피, 여기 자리가 넉넉하게 있습니다. | 누구든 &lt;inf&gt;무법자&lt;/inf&gt;를 데려오면 보상을 받습니다. 보시다시피, 여기 자리가 넉넉하게 있습니다. |
| 16 | `element/A1PrisonGuardian1End/dialog/Start/text` | &lt;inf&gt;범법자&lt;/inf&gt;를 다시 받고 있다! 마음대로 해보시지. 감옥에 자리는 충분하니까! | &lt;inf&gt;무법자&lt;/inf&gt;를 다시 받고 있다! 마음대로 해보시지. 감옥에 자리는 충분하니까! |
| 17 | `element/H1PrisonGuardian1/dialog/Start/text` | 저의 법적 의무는 여러분이 &lt;inf&gt;범법자&lt;/inf&gt;를 한 명 데려올 때마다 보상을 지급하는 것입니다. | 저의 법적 의무는 여러분이 &lt;inf&gt;무법자&lt;/inf&gt;를 한 명 데려올 때마다 보상을 지급하는 것입니다. |
| 18 | `element/G2PrisonGuardian1/dialog/Start/text` | 보상을 받으러 왔습니까? 어디 데려온 &lt;inf&gt;범법자&lt;/inf&gt;를 한번 보죠. | 보상을 받으러 왔습니까? 어디 데려온 &lt;inf&gt;무법자&lt;/inf&gt;를 한번 보죠. |
| 19 | `element/PrisonGuardian/props.goals/line0/props.helpTip` | &lt;b&gt;범법자&lt;/b&gt;를 붙잡아 감옥으로 데려가야 합니다. | &lt;b&gt;무법자&lt;/b&gt;를 붙잡아 감옥으로 데려가야 합니다. |
| 20 | `counter/OutlawsAllies/name` | 범법자와 같은 편이 되어 승리한 전투 | 무법자와 같은 편이 되어 승리한 전투 |
| 21 | `item/MediumHelmetRareFugitiveOutlaws/desc` | 범법자가 일반적으로 쓰는 철갑투구입니다. | 무법자가 일반적으로 쓰는 철갑투구입니다. |
| 22 | `element/ConfessionNoPrisoner/dialog/Choices/choices/line4/props.tipText` | [XX]범법자를 붙잡는 것을 제안합니다 | [XX]무법자를 붙잡는 것을 제안합니다 |
| 23 | `item/LightHelmetRareFugitiveOutlaws/desc` | 범법자가 일반적으로 쓰는 머리덮개입니다. | 무법자가 일반적으로 쓰는 머리덮개입니다. |
| 24 | `confessions/ConfessionNoPrisoner/data/line0/choices/line0/texts/line0/text` | [XX]범법자를 붙잡자고 제안합니다 | [XX]무법자를 붙잡자고 제안합니다 |
| 25 | `skill/GluckRenfort/desc` | 범법자를 소환하여 지원받습니다. | 무법자를 소환하여 지원받습니다. |
| 26 | `element/ConfessionCompanionBetrayed/dialog/Choices/choices/line0/props.tipText` | [XX]범법자 생활을 그만둡니다 | [XX]무법자 생활을 그만둡니다 |
| 27 | `item/MediumArmorCommonOutlaws/name` | 범법자의 주름 갑옷 | 무법자의 주름 갑옷 |
| 28 | `item/HeavyHelmetRareFugitiveOutlaws/desc` | 일반적으로 범법자가 쓰는 투구입니다. | 일반적으로 무법자가 쓰는 투구입니다. |
| 29 | `item/MediumArmorUncoOutlaws/name` | 범법자의 겹갑옷 | 무법자의 겹갑옷 |
| 30 | `item/LightArmorUncoOutlaws/name` | 범법자의 화려한 기사망토 | 무법자의 화려한 기사망토 |
| 31 | `item/HeavyArmorUncoOutlaws/name` | 범법자의 가슴보호갑 | 무법자의 가슴보호갑 |
| 32 | `item/LightHelmetUncoOutlaws/name` | 범법자의 장식 머리덮개 | 무법자의 장식 머리덮개 |
| 33 | `item/MediumHelmetCommonOutlaws/name` | 범법자의 철갑투구 | 무법자의 철갑투구 |
| 34 | `item/LightArmorCommonOutlaws/name` | 범법자의 기사망토 | 무법자의 기사망토 |
| 35 | `item/HeavyHelmetUncoOutlaws/name` | 범법자의 투구 | 무법자의 투구 |
| 36 | `item/LightHelmetCommonOutlaws/name` | 범법자의 머리덮개 | 무법자의 머리덮개 |
| 37 | `groupType/Outlaws/name` | 범법자 | 무법자 |
| 38 | `element/FiefdomPrison01Guardian/dialog/NoSlotAvailable/text` | 군주님들, 굉장한 광경입니다!<br>이 범법자들이 전부 제 감옥에 꼼짝 없이 갇혀 있잖습니까!<br>죄수를 더 데려오면 우리가 여기에서 일구어 놓은 조화가 깨질 겁니다. 안 그렇습니까? | 군주님들, 굉장한 광경입니다!<br>이 무법자들이 전부 제 감옥에 꼼짝 없이 갇혀 있잖습니까!<br>죄수를 더 데려오면 우리가 여기에서 일구어 놓은 조화가 깨질 겁니다. 안 그렇습니까? |
| 39 | `element/A1TowerBadBandit1/dialog/Start/text` | 날 죽이고 싶다면 그렇게 해. 말리지 않겠어.<br>범법자로 살던 시절은 이제 과거가 되었으니, 싸움은 하지 않겠다. | 날 죽이고 싶다면 그렇게 해. 말리지 않겠어.<br>무법자로 살던 시절은 이제 과거가 되었으니, 싸움은 하지 않겠다. |
| 40 | `element/A1ReligiousBanditsArmy2Leader/dialog/End/text` | 완전히 미친 건 아닌 모양이군요.<br>지금부터 범법자들이나 그놈들이 거짓으로 하는 약속을 믿지 마십시오. | 완전히 미친 건 아닌 모양이군요.<br>지금부터 무법자들이나 그놈들이 거짓으로 하는 약속을 믿지 마십시오. |
| 41 | `element/A2PrisonGuardian/dialog/Start/text` | 용병대, 여기에 빈손으로 온 게 아니기를 바란다.<br>백작께서는 언제나 감옥에 &lt;b&gt;범법자&lt;/b&gt;들을 가득 채워 놓으라고 하신다.<br>&lt;b&gt;늑대인간&lt;/b&gt;도 받으실 거다. 뭐, 너희가 잡아 올 수만 있다면 말이지만! | 용병대, 여기에 빈손으로 온 게 아니기를 바란다.<br>백작께서는 언제나 감옥에 &lt;b&gt;무법자&lt;/b&gt;들을 가득 채워 놓으라고 하신다.<br>&lt;b&gt;늑대인간&lt;/b&gt;도 받으실 거다. 뭐, 너희가 잡아 올 수만 있다면 말이지만! |
| 42 | `item/MediumHelmetUncoOutlaws/name` | 범법자의 철갑투구 | 무법자의 철갑투구 |
| 43 | `confessions/ConfessionCompanionBetrayed/data/line1/choices/line0/texts/line0/text` | [XX]범법자 생활을 그만둡니다 | [XX]무법자 생활을 그만둡니다 |
| 44 | `trait/PeopleProtector/desc` | 군단 대장으로서의 경력을 포기하고 목숨을 바쳐 시민을 지키기로 한 인물입니다.<br><br>해당 동료가 범법자와 교전할 때마다 용맹 포인트 1을 생성합니다. | 군단 대장으로서의 경력을 포기하고 목숨을 바쳐 시민을 지키기로 한 인물입니다.<br><br>해당 동료가 무법자와 교전할 때마다 용맹 포인트 1을 생성합니다. |
| 45 | `trait/ReformedCharacter/desc` | 강도단의 삶을 버리고 용병으로서의 길을 선택하면서, 아무런 회한 없이 이전 동료들을 사냥하는 인물입니다.<br><br>범법자를 감옥으로 인도할 때 보상이 ::percent_value:: 증가합니다. | 강도단의 삶을 버리고 용병으로서의 길을 선택하면서, 아무런 회한 없이 이전 동료들을 사냥하는 인물입니다.<br><br>무법자를 감옥으로 인도할 때 보상이 ::percent_value:: 증가합니다. |

#### Forge — 제련/제련소 → 단조/대장간 — 79

'Forge / Smithing' was rendered as 제련(소); corrected to the forge-working term 단조/대장간. (place names, NPCs, tutorial, item text)

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/FiefdomThroneRoom01Steward/dialog/ConstructionMission3/text` | 가장 먼저 할 일은 생산 건물을 짓는 거예요. &lt;b&gt;제련소&lt;/b&gt;, &lt;b&gt;약제사의 사무실&lt;/b&gt;, &lt;b&gt;농장&lt;/b&gt; 같은 게 좋겠죠. 그다음 그곳에서 만들거나 기르고 싶은 걸 결정하기만 하면 돼요. | 가장 먼저 할 일은 생산 건물을 짓는 거예요. &lt;b&gt;대장간&lt;/b&gt;, &lt;b&gt;약제사의 사무실&lt;/b&gt;, &lt;b&gt;농장&lt;/b&gt; 같은 게 좋겠죠. 그다음 그곳에서 만들거나 기르고 싶은 걸 결정하기만 하면 돼요. |
| 2 | `item/Splitter/desc` | 알렉사는 전쟁으로 큰 충격을 받았습니다. 그래서 절단기를 제련해 냈을 때, 나무를 베는 데만 쓰겠다고 맹세했습니다. 하지만 며칠 후, 알렉사는 알라자르 군주의 목을 베었습니다. | 알렉사는 전쟁으로 큰 충격을 받았습니다. 그래서 절단기를 단조해 냈을 때, 나무를 베는 데만 쓰겠다고 맹세했습니다. 하지만 며칠 후, 알렉사는 알라자르 군주의 목을 베었습니다. |
| 3 | `item/MaceRareFugitive17/desc` | 이름은 너무하다 싶을 정도로 단순하지만, 신중하게 제련되어 대단히 뛰어난 품질을 자랑하는 둔기입니다. | 이름은 너무하다 싶을 정도로 단순하지만, 신중하게 단조되어 대단히 뛰어난 품질을 자랑하는 둔기입니다. |
| 4 | `item/Anvil/desc` | 동료 한 명을 선택하여 광석, 가죽, 나무를 사용하여 무기와 갑옷을 제련하게 합니다. | 동료 한 명을 선택하여 광석, 가죽, 나무를 사용하여 무기와 갑옷을 단조하게 합니다. |
| 5 | `element/T6BisChurchPeasantClone1bis/dialog/Next3/text` | 제 제련소로 돌아가겠습니다. 뭐든 필요한 게 있으면 저에게 오십시오. | 제 대장간으로 돌아가겠습니다. 뭐든 필요한 게 있으면 저에게 오십시오. |
| 6 | `bonus/BlacksmithResources/desc` | 일정 확률로, 제련에 사용한 자원 일부를 회수합니다. | 일정 확률로, 단조에 사용한 자원 일부를 회수합니다. |
| 7 | `item/ForgeTrade/desc` | 부대가 제련소에서 상당한 수입을 기대할 수 있습니다. | 부대가 대장간에서 상당한 수입을 기대할 수 있습니다. |
| 8 | `notify/A1HauntedCastleCrocopork/props.texts/line0/text` | 하라그 혼령 하나가 성의 제련소 쪽으로 도망쳤습니다. | 하라그 혼령 하나가 성의 대장간 쪽으로 도망쳤습니다. |
| 9 | `trait/Blacksmith/desc` | 설계도를 배워 마을 제련소에서 물건을 제련할 수 있습니다. | 설계도를 배워 마을 대장간에서 물건을 단조할 수 있습니다. |
| 10 | `bonus/BlacksmithApprentice/desc` | 수습 등급이 되면 설계도를 배워 물건을 제련할 수 있습니다. | 수습 등급이 되면 설계도를 배워 물건을 단조할 수 있습니다. |
| 11 | `bonus/BlacksmithCompanion/desc` | 기능장 등급이 되면 설계도를 배워 물건을 제련할 수 있습니다. | 기능장 등급이 되면 설계도를 배워 물건을 단조할 수 있습니다. |
| 12 | `bonus/BlacksmithMaster/desc` | 대가 등급이 되면 설계도를 배워 물건을 제련할 수 있습니다. | 대가 등급이 되면 설계도를 배워 물건을 단조할 수 있습니다. |
| 13 | `bonus/CraftedWeaponsStatsBonus/desc` | 제련된 무기의 능력치가 ::percent_value:: 증가합니다. | 단조된 무기의 능력치가 ::percent_value:: 증가합니다. |
| 14 | `element/T7Blacksmith/dialog/Repair/text` | 이 제련소는 내 것, 나만의 것이오. | 이 대장간은 내 것, 나만의 것이오. |
| 15 | `bonus/CraftedArmorsStatsBonus/desc` | 제련된 갑옷의 능력치가 ::percent_value:: 증가합니다. | 단조된 갑옷의 능력치가 ::percent_value:: 증가합니다. |
| 16 | `counter/Blacksmith03/desc` | III급 무기/갑옷 ::value::개 제련 | III급 무기/갑옷 ::value::개 단조 |
| 17 | `counter/Blacksmith02/desc` | II급 무기/갑옷 ::value::개 제련 | II급 무기/갑옷 ::value::개 단조 |
| 18 | `counter/Blacksmith04/desc` | IV급 무기/갑옷 ::value::개 제련 | IV급 무기/갑옷 ::value::개 단조 |
| 19 | `counter/ForgeQuality3/name` | 고품질 제련 물품 | 고품질 단조 물품 |
| 20 | `counter/Blacksmith01/desc` | I급 무기/갑옷 ::value::개 제련 | I급 무기/갑옷 ::value::개 단조 |
| 21 | `place/G2Forge/world.name` | 대가 맥델린의 제련소 | 대가 맥델린의 대장간 |
| 22 | `goal/ForgeSomething/props.reminderDialog/line0/text` | [XX] 제련소가 절 부르는군요. | [XX] 대장간이 절 부르는군요. |
| 23 | `place/T9TerHall/world.name` | 대가 그리모알드의 제련소 | 대가 그리모알드의 대장간 |
| 24 | `place/T9Forge/world.name` | 대가 할레인의 제련소 | 대가 할레인의 대장간 |
| 25 | `place/T2Forge/world.name` | 대가 솔라세아의 제련소 | 대가 솔라세아의 대장간 |
| 26 | `place/T7bisForge/world.name` | 대가 팔라드의 제련소 | 대가 팔라드의 대장간 |
| 27 | `place/T3BisForge/world.name` | 대가 레마클의 제련소 | 대가 레마클의 대장간 |
| 28 | `place/T5Forge/world.name` | 대가 아르눌프의 제련소 | 대가 아르눌프의 대장간 |
| 29 | `place/T7Forge/world.name` | 대가 에라니의 제련소 | 대가 에라니의 대장간 |
| 30 | `item/ForgeTrade/name` | 제련한 물품의 거래 | 단조한 물품의 거래 |
| 31 | `place/T9BisForge/world.name` | 대가 다그마의 제련소 | 대가 다그마의 대장간 |
| 32 | `place/T1Forge/world.name` | 대가 훌란의 제련소 | 대가 훌란의 대장간 |
| 33 | `place/T6Forge/world.name` | 대가 네지타의 제련소 | 대가 네지타의 대장간 |
| 34 | `place/T6terForge/world.name` | 대가 리힘의 제련소 | 대가 리힘의 대장간 |
| 35 | `place/E2R2CitadelForge/world.name` | 대가 리비아의 제련소 | 대가 리비아의 대장간 |
| 36 | `place/T3Forge/world.name` | 대가 마스의 제련소 | 대가 마스의 대장간 |
| 37 | `tutorial/TutoForge/title` | 제련 방법을 배워봅니다! | 단조 방법을 배워봅니다! |
| 38 | `place/T5BisForge/world.name` | 대가 이르미의 제련소 | 대가 이르미의 대장간 |
| 39 | `place/T6bisForge/world.name` | 대가 셰드의 제련소 | 대가 셰드의 대장간 |
| 40 | `place/E3Forge/world.name` | 대가 앰마의 제련소 | 대가 앰마의 대장간 |
| 41 | `place/T4bisForge/world.name` | 대가 다나의 제련소 | 대가 다나의 대장간 |
| 42 | `itemType/BundleForge/name` | 제련 설계도 | 단조 설계도 |
| 43 | `item/Forgecraft/name` | 제련의 기술 | 단조의 기술 |
| 44 | `place/A1HauntedCastleForge/world.name` | 버려진 제련소 | 버려진 대장간 |
| 45 | `place/T9TerForgeCave/world.name` | 제련소 지하실 | 대장간 지하실 |
| 46 | `counter/WeaponsCrafted/name` | 제련한 무기 | 단조한 무기 |
| 47 | `item/BackAccBlacksmithResources/name` | 제련 집게 | 단조 집게 |
| 48 | `counter/ArmorsCrafted/name` | 제련한 갑옷 | 단조한 갑옷 |
| 49 | `place/A1CastleForge/world.name` | 제련소 | 대장간 |
| 50 | `place/FV3Forge/world.name` | 제련소 | 대장간 |
| 51 | `place/A2CastleForge/world.name` | 제련소 | 대장간 |
| 52 | `place/FV4Forge/world.name` | 제련소 | 대장간 |
| 53 | `place/FV5Forge/world.name` | 제련소 | 대장간 |
| 54 | `place/CastleLaheartForge/world.name` | 제련소 | 대장간 |
| 55 | `place/CastleHeillmarForge/world.name` | 제련소 | 대장간 |
| 56 | `place/FV1Forge/world.name` | 제련소 | 대장간 |
| 57 | `place/FV2Forge/world.name` | 제련소 | 대장간 |
| 58 | `element/FiefdomForgeBlacksmith/dialog/Start/text` | 뭐든 물어보십시오. <br>이 제련소는 제 것이지만, 동시에 여러분의 것이기도 합니다! | 뭐든 물어보십시오. <br>이 대장간은 제 것이지만, 동시에 여러분의 것이기도 합니다! |
| 59 | `element/E3ForgeBlacksmith/dialog/Start/text` | 누구든 막심 장군님을 안 좋게 얘기하는 건 용납하지 않겠다.<br>선동가나 배신자는 내 제련소에 들이지 않는다! | 누구든 막심 장군님을 안 좋게 얘기하는 건 용납하지 않겠다.<br>선동가나 배신자는 내 대장간에 들이지 않는다! |
| 60 | `fiefPlace/FiefPlace_Forge/names.defaultName` | 제련소 | 대장간 |
| 61 | `fiefPlace/FiefPlace_Forge/names.pluralName` | 제련소 | 대장간 |
| 62 | `icon/PathMight/desc` | '권력과 영광'의 길에는 위험하고 무시무시한 적이 가득하지만, 이를 이겨내는 자에게는 굉장한 보상이 주어집니다.<br><br>최고의 갑옷을 제련하고, 가장 용감한 동료들을 모아 함께 싸우며 다섯 왕국의 가장 먼 구석까지 명성을 드높일 수 있습니다. | '권력과 영광'의 길에는 위험하고 무시무시한 적이 가득하지만, 이를 이겨내는 자에게는 굉장한 보상이 주어집니다.<br><br>최고의 갑옷을 단조하고, 가장 용감한 동료들을 모아 함께 싸우며 다섯 왕국의 가장 먼 구석까지 명성을 드높일 수 있습니다. |
| 63 | `icon/CraftAnvil/text` | 제련 | 단조 |
| 64 | `element/Anvil/dialog/ActionName/text` | 제련 | 단조 |
| 65 | `element/FiefdomBarracksBlacksmith/dialog/Next1/choices/line0/props.customTxt` | 제련 | 단조 |
| 66 | `element/E2R4HideoutAnvil/dialog/ActionName/text` | 제련 | 단조 |
| 67 | `element/IR2RuinsRoom14Anvil/dialog/Start/choices/line0/props.customTxt` | 제련 | 단조 |
| 68 | `item/AxeUncoCraftT2/desc` | 추적자들 말로는 이런 도끼는 제련한 대장장이만을 주인으로 인식한다고 합니다. | 추적자들 말로는 이런 도끼는 단조한 대장장이만을 주인으로 인식한다고 합니다. |
| 69 | `item/AxeUncoCraftT4/desc` | 이런 도끼를 제대로 제련하려면 상당한 기술이 필요하지만, 하나만 만들어도 대장장이는 부유해질 수 있습니다. | 이런 도끼를 제대로 단조하려면 상당한 기술이 필요하지만, 하나만 만들어도 대장장이는 부유해질 수 있습니다. |
| 70 | `item/ThrowingSicklePetrifyingT4/desc` | 뛰어난 품질의 강철을 제련하고 가장 교활한 독을 발라 만들어 놀라운 무기가 된 대낫입니다. | 뛰어난 품질의 강철을 단조하고 가장 교활한 독을 발라 만들어 놀라운 무기가 된 대낫입니다. |
| 71 | `item/MediumArmorUncoCraftT4/desc` | 조잡해 보이는 견갑이지만, 사실 다섯 왕국에서 제련할 수 있는 최고의 갑옷 중 하나입니다. | 조잡해 보이는 견갑이지만, 사실 다섯 왕국에서 단조할 수 있는 최고의 갑옷 중 하나입니다. |
| 72 | `item/MediumHelmetUncoGuard/desc` | 중위는 기능공 대가가 제련한 걸쇠투구를 착용합니다. | 중위는 기능공 대가가 단조한 걸쇠투구를 착용합니다. |
| 73 | `item/MediumHelmetCommonAlazar/desc` | 볏차양투구가 더 튼튼하도록 단일 형체로 제련하는 것은 알라자르의 명예가 걸린 문제입니다. | 볏차양투구가 더 튼튼하도록 단일 형체로 단조하는 것은 알라자르의 명예가 걸린 문제입니다. |
| 74 | `item/LayerRareCriticalMovement/desc` | 비용도 많이 들고 제련하기도 어려운 보강판으로서, 가장 야심이 큰 강도단만 사용합니다. | 비용도 많이 들고 단조하기도 어려운 보강판으로서, 가장 야심이 큰 강도단만 사용합니다. |
| 75 | `item/Charcoal/desc` | 석탄은 철과 함께 강력한 무기와 갑옷을 제련하는 데 사용합니다. | 석탄은 철과 함께 강력한 무기와 갑옷을 단조하는 데 사용합니다. |
| 76 | `bonus/AdditionnalLayerSlot/desc` | 제련된 갑옷에는 추가 갑옷판 자리 ::value::칸(최대 3칸)이 있습니다. | 단조된 갑옷에는 추가 갑옷판 자리 ::value::칸(최대 3칸)이 있습니다. |
| 77 | `bonus/LeftHandedForge/desc` | 왼손 무기를 제련하려면 유형별로 부품 ::value::개(최소 1개)가 필요합니다. | 왼손 무기를 단조하려면 유형별로 부품 ::value::개(최소 1개)가 필요합니다. |
| 78 | `bonus/BlacksmithConfirme/desc` | 숙련 등급이 되면 설계도를 배워 물건을 제련할 수 있습니다. 물건을 개조하여 품질을 높일 수 있습니다. | 숙련 등급이 되면 설계도를 배워 물건을 단조할 수 있습니다. 물건을 개조하여 품질을 높일 수 있습니다. |
| 79 | `goal/ForgeSomething/desc` | ::validateCond[0].target:: 제련 | ::validateCond[0].target:: 단조 |

#### Priestess — 사제 → 여사제 — 20

A female priest was labelled 빛의 사제; corrected to 빛의 여사제. (dialogue, names, objectives)

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/T6ChurchPriestLightClone/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 2 | `element/T6ChurchPriestLight/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 3 | `element/PriestEleorAbbey/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 4 | `element/PriestLoreT2/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 5 | `element/E2R2CitadelAbbayePriest2/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 6 | `element/FiefdomChurch01LightPriest01/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 7 | `element/T5ChurchPriest1/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 8 | `element/T9TerChurchPriest/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 9 | `element/T9TerChurchPriestBis/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 10 | `element/E2R6MinePriest/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 11 | `element/E3SmallChurchPriest/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 12 | `element/G2CathedralPriest1/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 13 | `element/G2SawmillPriest/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 14 | `element/G2SmallChurchPriest1/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 15 | `element/H1SawmillEyeLeader/npc.name` | 빛의 사제 $NAME | 빛의 여사제 $NAME |
| 16 | `element/Tavern_Choice_36/npc.name` | 빛의 사제 | 빛의 여사제 |
| 17 | `element/E2R6MineSettingManager/dialog/MissionDesc1/text` | 빛의 사제를 도와야 합니다. | 빛의 여사제를 도와야 합니다. |
| 18 | `element/E2R6MineSettingManager/dialog/MissionDesc2/text` | 빛의 사제와 대화합니다. | 빛의 여사제와 대화합니다. |
| 19 | `element/G2CathedralSettingManager/props.goals/line0/props.helpTips/line0/text` | 빛의 사제에게 &lt;b&gt;&lt;img src="item/Wood"/&gt;나무 20개&lt;/b&gt; 또는 &lt;b&gt;&lt;img src="item/Sandstone"/&gt;사암석 10개&lt;/b&gt;를 가져가야 합니다. | 빛의 여사제에게 &lt;b&gt;&lt;img src="item/Wood"/&gt;나무 20개&lt;/b&gt; 또는 &lt;b&gt;&lt;img src="item/Sandstone"/&gt;사암석 10개&lt;/b&gt;를 가져가야 합니다. |
| 20 | `element/G2SawmillCitizens/dialog/Threat1/text` | 어떻게 내가 신성모독을 했다는 겁니까? 저는... 안 돼! 이 형제들은 절 보호하려고 여기 있는 겁니다. 저는 빛의 사제에게 손가락 하나도 대지 않을 겁니다! | 어떻게 내가 신성모독을 했다는 겁니까? 저는... 안 돼! 이 형제들은 절 보호하려고 여기 있는 겁니다. 저는 빛의 여사제에게 손가락 하나도 대지 않을 겁니다! |

#### Mecanism — 체계 → 격발 — 11

The crossbow skill term 'Mecanism' was rendered as 체계; corrected to 격발.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `skill/CrossbowBeast/name` | 짐승의 체계 | 짐승의 격발 |
| 2 | `skill/WarMecanism/name` | 전쟁 체계 | 전쟁 격발 |
| 3 | `skill/TrackMecanism/name` | 사냥 체계 | 사냥 격발 |
| 4 | `skill/EyeMecanism/name` | 눈의 체계 | 눈의 격발 |
| 5 | `skill/OriginalMecanism/name` | 근본 체계 | 근본 격발 |
| 6 | `skill/HackedMecanism/name` | 약탈한 체계 | 약탈한 격발 |
| 7 | `skill/ModifedMecanism/name` | 개조 체계 | 개조 격발 |
| 8 | `skill/QuietMecanism/name` | 조용한 체계 | 조용한 격발 |
| 9 | `skill/ArenaMecanism/name` | 개조된 투기장 체계 | 개조된 투기장 격발 |
| 10 | `skill/ArenaMecanismLegal/name` | 합법적 투기장 체계 | 합법적 투기장 격발 |
| 11 | `skill/Champion21Mecanism/name` | 균형 체계 | 균형 격발 |

#### Company — 회사 → 부대/무리 — 5

'Company' was literally translated as 회사 (a firm); corrected to 부대/무리 (a band).

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `group/MilitiaBountyHunter/props.name` | 형제회 회사 | 형제회 부대 |
| 2 | `element/FiefdomMarketplaceMerchantMaster/dialog/Next1/text` | 제가 모르는 거래나 모르는 길드는 없죠. 실제로 여기에서 훈련받은 사람처럼요!<br>저 같은 사람을 곁에 두시면 영지와 회사 모두 확실하게 번창할 겁니다. | 제가 모르는 거래나 모르는 길드는 없죠. 실제로 여기에서 훈련받은 사람처럼요!<br>저 같은 사람을 곁에 두시면 영지와 부대 모두 확실하게 번창할 겁니다. |
| 3 | `element/T7ComptoirSalesman2/dialog/Next1/text` | 잠시 시간을 내어 제가 취급하는 물건 좀 구경해 보세요!<br>여러분이 만든 교역로 덕분에 용병 회사에 필요한 물건을 모두 갖추어 놓았습니다. | 잠시 시간을 내어 제가 취급하는 물건 좀 구경해 보세요!<br>여러분이 만든 교역로 덕분에 용병 부대에 필요한 물건을 모두 갖추어 놓았습니다. |
| 4 | `startChoice/TroopFief/props.troopNames/line1/name` | 귀족 회사 | 귀족 무리 |
| 5 | `fiefAdministration/Mercenary/inf.desc` | 영지는 하나의 큰 회사나 마찬가지입니다. 그래서 용병대는 똑같은 규칙으로 다스립니다. | 영지는 하나의 큰 부대나 마찬가지입니다. 그래서 용병대는 똑같은 규칙으로 다스립니다. |

#### Galvanise — 충격/자극 → 고무 — 18

Galvanise (to rouse the troop) was mistranslated as 충격을 주다 (to shock); corrected to 고무하다. (confession choices, statuses, skills)

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `icon/MoraleGalvanized/desc` | 유닛이 충격을 받아, 주는 피해가 상당히 증가합니다. | 유닛이 고무되어, 주는 피해가 상당히 증가합니다. |
| 2 | `skill/CaptainSkill/name` | 부대에게 충격 주기 | 부대 고무하기 |
| 3 | `skill/LightHelmetDeserters/name` | 자극의 외침 | 고무의 외침 |
| 4 | `status/Galvanization/name` | 충격 | 고무됨 |
| 5 | `element/ConfessionEatCookedFood/dialog/Choices/choices/line0/props.customTxt` | 충격 주기 | 고무하기 |
| 6 | `element/ConfessionChampionDefeated/dialog/Choices/choices/line2/props.customTxt` | 충격 주기 | 고무하기 |
| 7 | `element/ConfessionFirstFreeZone/dialog/Choices/choices/line1/props.customTxt` | 자극 주기 | 고무하기 |
| 8 | `confessions/ConfessionEatCookedFood/data/line3/choices/line0/tipText` | 자극 주기 | 고무하기 |
| 9 | `confessions/ConfessionChampionDefeated/data/line4/choices/line0/tipText` | 자극 주기 | 고무하기 |
| 10 | `confessions/ConfessionFirstFreeZone/data/line0/choices/line1/tipText` | 자극 주기 | 고무하기 |
| 11 | `confessions/ConfessionLycanFight/data/line0/choices/line1/tipText` | 자극 주기 | 고무하기 |
| 12 | `element/ConfessionAnimalFight/dialog/Choices/choices/line6/props.tipText` | [MX]다른 사람들에게 충격을 주려고 도발합니다 | [MX]다른 사람들을 고무시키려고 도발합니다 |
| 13 | `element/ConfessionAnimalFight/dialog/Choices/choices/line7/props.tipText` | [FX]다른 사람들에게 충격을 주려고 도발합니다 | [FX]다른 사람들을 고무시키려고 도발합니다 |
| 14 | `element/ConfessionEatCookedFood/dialog/Choices/choices/line0/props.tipText` | [XX]어제의 음식 얘기를 하며 모두에게 충격을 줍니다. | [XX]어제의 음식 얘기를 하며 모두를 고무합니다. |
| 15 | `confessions/ConfessionAnimalFight/data/line0/choices/line0/texts/line0/text` | [MX]다른 사람들에게 충격을 주려고 도발합니다 | [MX]다른 사람들을 고무시키려고 도발합니다 |
| 16 | `confessions/ConfessionAnimalFight/data/line0/choices/line0/texts/line1/text` | [FX]다른 사람들에게 충격을 주려고 도발합니다 | [FX]다른 사람들을 고무시키려고 도발합니다 |
| 17 | `confessions/ConfessionEatCookedFood/data/line3/choices/line0/texts/line0/text` | [XX]어제의 음식 얘기를 하며 모두에게 충격을 줍니다. | [XX]어제의 음식 얘기를 하며 모두를 고무합니다. |
| 18 | `skill/CaptainSkill` | 부대에게 충격 주기 | 고무하는 울림 |

#### Sale price — 할인 가격 → 판매 가격 — 11

An item sale-price bonus was reversed as 할인 가격 (discount); corrected to 판매 가격 (sale). (traits, bonuses)

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `bonus/E3_ItemsPriceBonus/desc` | 롬벨에서 모든 아이템의 할인 금액이 ::percent_value:: 증가합니다. | 롬벨에서 모든 아이템의 판매 가격이 ::percent_value:: 증가합니다. |
| 2 | `bonus/AntiquitiesPriceBonus/desc` | 연구된 고대 유물의 할인 가격이 ::percent_value::씩 증가합니다. | 연구된 고대 유물의 판매 가격이 ::percent_value::씩 증가합니다. |
| 3 | `bonus/BonusCraftedItemPrice/desc` | 제작된 물건의 할인 가격이 ::percent_value::씩 증가합니다. | 제작된 물건의 판매 가격이 ::percent_value:: 증가합니다. |
| 4 | `bonus/LuxuriesPriceBonus/desc` | 호화품의 할인 가격이 ::percent_value::증가합니다. | 호화품의 판매 가격이 ::percent_value:: 증가합니다. |
| 5 | `bonus/AntiquityPrice/desc` | 고대 유물의 할인 가격이 ::percent_value:: 증가합니다. | 고대 유물의 판매 가격이 ::percent_value:: 증가합니다. |
| 6 | `bonus/TradeGoodsPriceBonus/desc` | 교역품의 할인 가격이 ::percent_value:: 증가합니다. | 교역품의 판매 가격이 ::percent_value:: 증가합니다. |
| 7 | `trait/Charismatic/desc` | 모든 아이템의 할인 가격이 ::percent_value:: 오릅니다. | 모든 아이템의 판매 가격이 ::percent_value:: 오릅니다. |
| 8 | `bonus/AntiquityPrice/props.negativeDesc` | 고대 유물의 할인 가격이 ::percent_value:: 감소합니다. | 고대 유물의 판매 가격이 ::percent_value:: 감소합니다. |
| 9 | `bonus/WeaponsPriceBonus/desc` | 무기의 할인 가격이 품질 포인트당 ::percent_value::씩 증가합니다. | 무기의 판매 가격이 품질 포인트당 ::percent_value::씩 증가합니다. |
| 10 | `bonus/ArmorsPriceBonus/desc` | 갑옷의 할인 가격이 품질 포인트당 ::percent_value::씩 증가합니다. | 갑옷의 판매 가격이 품질 포인트당 ::percent_value::씩 증가합니다. |
| 11 | `bonus/ItemsPriceBonus/desc` | 모든 아이템의 할인 가격이 ::percent_value:: 증가합니다. | 모든 아이템의 판매 가격이 ::percent_value:: 증가합니다. |

#### Mace — 곤봉/철퇴 → 둔기 — 5

The Mace weapon family was mixed as 곤봉/철퇴; unified to 둔기.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/ConfessionFriendlyFire/dialog/StartAggressive_XX/text` | 또 한 번 갈비뼈를 곤봉으로 맞거나 엉덩이에 화살을 맞으면, 맹세코 그 범인의 팔을 잡아 뜯어서 그걸로 놈의 머리를 후려치겠습니다! | 또 한 번 갈비뼈를 둔기로 맞거나 엉덩이에 화살을 맞으면, 맹세코 그 범인의 팔을 잡아 뜯어서 그걸로 놈의 머리를 후려치겠습니다! |
| 2 | `confessions/ConfessionFriendlyFire/data/line4/introDialog/line0/text` | [XX]또 한 번 갈비뼈를 곤봉으로 맞거나 엉덩이에 화살을 맞으면, 맹세코 그 범인의 팔을 잡아 뜯어서 그걸로 놈의 머리를 후려치겠습니다! | [XX]또 한 번 갈비뼈를 둔기로 맞거나 엉덩이에 화살을 맞으면, 맹세코 그 범인의 팔을 잡아 뜯어서 그걸로 놈의 머리를 후려치겠습니다! |
| 3 | `item/Mace2HRareFugitive01/desc` | 로젠이 보호하기로 한 상인들이 자는 동안에 살해할 때 쓴 철퇴입니다. | 로젠이 보호하기로 한 상인들이 자는 동안에 살해할 때 쓴 둔기입니다. |
| 4 | `item/Mace2HRareFugitive15/desc` | 그 그림자가 아직도 하라그 주민들을 괴롭히고 있는 철퇴입니다. | 그 그림자가 아직도 하라그 주민들을 괴롭히고 있는 둔기입니다. |
| 5 | `item/Mace2HUncoCraftT2/name` | 유령 양손 망치 | 유령 양손 둔기 |

#### Weald — 광야 → 삼림지 — 3

Weald (forest land) was mistranslated as 광야 (wilderness); corrected to 삼림지.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `startChoice/TroopTrapper/props.troopNames/line3/name` | 광야의 살인자들 | 삼림지의 살인자들 |
| 2 | `item/Mutagen3/name` | 광야 포자 | 삼림지 포자 |
| 3 | `bonus/A2_ShadowResistance/desc` | 광야에서 도망칠 때 더는 부대가 상처 때문에 괴로움을 겪지 않습니다. | 삼림지에서 도망칠 때 더는 부대가 상처 때문에 괴로움을 겪지 않습니다. |

#### Empire — 에도란 제국 → 에도란 왕국 — 2

'Edoran Empire' was rendered 제국; corrected to 왕국 to match the setting.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/E1Sport/props.texts/line0/text` | 에도란 제국 병참장교가 보낸 전갈이 아르트에 도착했습니다: 이제 군단병은 루스트 경기에 나갈 수 있습니다. | 에도란 왕국 병참장교가 보낸 전갈이 아르트에 도착했습니다: 이제 군단병은 루스트 경기에 나갈 수 있습니다. |
| 2 | `item/WarChronicles/desc` | 에도란 제국 시대에 일어났던 일련의 군사 작전이 자세하게 기술된 책입니다. | 에도란 왕국 시대에 일어났던 일련의 군사 작전이 자세하게 기술된 책입니다. |

#### Other terminology — 1

Other terminology and notation unification items.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `item/BundleThrowingLeftHandSpecialT5/desc` | 다음 &lt;narrator&gt;특별 투척 무기&lt;/narrator&gt; 설계도를 배웁니다: | 다음 &lt;narrator&gt;특수 투척 무기&lt;/narrator&gt; 설계도를 배웁니다: |

### 3. Proper nouns & notation

#### Ihria — 이리아/이리안 → 이라아 — 13

The Verelion people 'Ihria' was variously written 이리아/이리안; unified to 이라아.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/B1LibraryBookshelf3/dialog/Next2/text` | &lt;narrator&gt;영주와 기타 지방 벨레리온 지도자들은 무기를 내려놓고, 디흐야라는 새 권력에 복종하며, 이리아 국민들과 동등한 존재로 여겨질 것이다...&lt;/narrator&gt; | &lt;narrator&gt;영주와 기타 지방 벨레리온 지도자들은 무기를 내려놓고, 디흐야라는 새 권력에 복종하며, 이라아 국민들과 동등한 존재로 여겨질 것이다...&lt;/narrator&gt; |
| 2 | `element/B1MillHusband/dialog/Start/text` | 장모님 고향의 음식을 만들어서 감동하게 해드리려고 합니다. 그런데 이리아 요리는 잘 모르거든요. | 장모님 고향의 음식을 만들어서 감동하게 해드리려고 합니다. 그런데 이라아 요리는 잘 모르거든요. |
| 3 | `element/T6quaterTavernBelerian1/dialog/Start/text` | 해적질은 항상 있었지만, 이리안 사람들이 온 이후로는 점점 심각해지기만 합니다! | 해적질은 항상 있었지만, 이라아 사람들이 온 이후로는 점점 심각해지기만 합니다! |
| 4 | `element/S1WreckBelerionCarpenter/dialog/Start/text` | 바다가 뭘 토해냈는지 보시오. 이리아 배요.<br>저렇게 많이 부서졌는데, 가라앉지 않는다니 놀라운 일이요. | 바다가 뭘 토해냈는지 보시오. 이라아 배요.<br>저렇게 많이 부서졌는데, 가라앉지 않는다니 놀라운 일이요. |
| 5 | `element/B1ArenaMaster/dialog/Start/text` | 이리안 사람들은 처음 이곳에 왔을 때, 투기장 싸움이 야만적이라고 생각했습니다. 하지만 지금은, 언제나 관중석이 관객으로 가득 찬답니다. | 이라아 사람들은 처음 이곳에 왔을 때, 투기장 싸움이 야만적이라고 생각했습니다. 하지만 지금은, 언제나 관중석이 관객으로 가득 찬답니다. |
| 6 | `element/B1BeachBelerionHaliosClone/dialog/Weapon2/text` | 성 제루시여! 이게 300년 전에 쓰였던 무기란 말입니까? 창처럼 보이기도 하고, 이리아 쇠뇌살로 보이기도 하는군요.<br>좀 더 둘러보면서 또 흥미로운 무언가가 나오는지 확인해 봅시다! | 성 제루시여! 이게 300년 전에 쓰였던 무기란 말입니까? 창처럼 보이기도 하고, 이라아 쇠뇌살로 보이기도 하는군요.<br>좀 더 둘러보면서 또 흥미로운 무언가가 나오는지 확인해 봅시다! |
| 7 | `element/B1BeachBelerionHaliosClone/dialog/Weapon4/text` | 단창인가요? 이리안 사람들이 쇠뇌에 쓰던 쇠뇌살 같군요. 저런 무기를 든 괴물과 맞서다니, 벨레리온은 정말 용감무쌍한 분이었나 봅니다. | 단창인가요? 이라아 사람들이 쇠뇌에 쓰던 쇠뇌살 같군요. 저런 무기를 든 괴물과 맞서다니, 벨레리온은 정말 용감무쌍한 분이었나 봅니다. |
| 8 | `element/B1CastleHaliosHector/dialog/Start/text` | 벨레리온 사람들은 그저 잘 속아 넘어가는 겁쟁이들일 뿐입니다! 벨레리온 사람이나 이리안 사람이나 똑같습니다! 진짜 뱃사람이 아닙니다. 배짱도 없는 어린애일 뿐이죠! | 벨레리온 사람들은 그저 잘 속아 넘어가는 겁쟁이들일 뿐입니다! 벨레리온 사람이나 이라아 사람이나 똑같습니다! 진짜 뱃사람이 아닙니다. 배짱도 없는 어린애일 뿐이죠! |
| 9 | `element/B1CastleMainWoman2/dialog/Start/text` | 야영지에 쳐들어오는 해적들을 막아 내는 일에 매달려 있다면, 유령 무리와 싸울 수는 없습니다. 이리안들이 우리 임무의 중요성을 깨닫지 못했다면, 완전히 멸망하는 처지가 되었을 겁니다. | 야영지에 쳐들어오는 해적들을 막아 내는 일에 매달려 있다면, 유령 무리와 싸울 수는 없습니다. 이라아들이 우리 임무의 중요성을 깨닫지 못했다면, 완전히 멸망하는 처지가 되었을 겁니다. |
| 10 | `element/B1FarmTulesFarmer/dialog/Start/text` | 그렇게는 못 한다!!<br>이리안들이 죄수를 넘기라고 한다. | 그렇게는 못 한다!!<br>이라아들이 죄수를 넘기라고 한다. |
| 11 | `element/B1DesignedMission1Leader/dialog/Start/text` | 용병대, 물러나라!<br>이리안 사람들은 자신들의 이중성에 대한 책임을 져야 한다! | 용병대, 물러나라!<br>이라아 사람들은 자신들의 이중성에 대한 책임을 져야 한다! |
| 12 | `element/T6BisChurchPriestLightCloneBis/dialog/Start/text` | 솔직히 말해서, 왜 이리안 사람들은 자기네를 배신한 신들에게 여전히 기도를 올리는지 이해가 안 갑니다. | 솔직히 말해서, 왜 이라아 사람들은 자기네를 배신한 신들에게 여전히 기도를 올리는지 이해가 안 갑니다. |
| 13 | `element/T6PiratesTavern1Wrestling/dialog/Start/text` | 해적들은 동료들이 한 번도 들어본 적 없는 이리아 놀이를 하고 있습니다. | 해적들은 동료들이 한 번도 들어본 적 없는 이라아 놀이를 하고 있습니다. |

#### Gladius — 언월도/군단단검 → 글라디우스 — 9

The Roman short sword Gladius was rendered as 언월도 (a Chinese glaive) or 군단단검; unified to 글라디우스.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `item/SwordRareFugitive19/desc` | 어떤 이방인의 규칙에 따라 한 사람에게서 다른 사람에게로 전해 내려올 뿐, 나머지는 수수께끼에 싸인 군단단검입니다. | 어떤 야만적인 규칙에 따라 한 사람에게서 다른 사람에게로 전해 내려올 뿐, 나머지는 수수께끼에 싸인 글라디우스입니다. |
| 2 | `item/SwordStart/name` | 녹슨 언월도 | 녹슨 글라디우스 |
| 3 | `item/SwordStart/desc` | 낡은 언월도는 한 때 어느 병사가 소유했던 것입니다. | 낡은 글라디우스는 한 때 어느 병사가 소유했던 것입니다. |
| 4 | `item/SwordCommonLegion/name` | 군단병의 군단단검 | 군단병의 글라디우스 |
| 5 | `item/SwordCommonLegion/desc` | 별 볼 일 없는 군단단검이지만, 에도란 왕국으로부터 받은 선물입니다. | 별 볼 일 없는 글라디우스지만, 에도란 왕국으로부터 받은 선물입니다. |
| 6 | `item/SwordUncoCraftT2/name` | 유령 군단단검 | 유령 글라디우스 |
| 7 | `item/SwordRareInquisition/name` | 눈의 군단단검 | 눈의 글라디우스 |
| 8 | `item/Sword2HUncoCraftT2/name` | 유령 대군단단검 | 유령 대형 글라디우스 |
| 9 | `item/Sword2HUncoCraftT2/desc` | 대군단단검에서 특유의 약간 살벌한 기운이 뿜어나옵니다. 그래서 군단단검을 소유한 사람은 보통 잠자기 전에 옆으로 치워놓습니다. | 대형 글라디우스에서 특유의 약간 살벌한 기운이 뿜어나옵니다. 그래서 글라디우스를 소유한 사람은 보통 잠자기 전에 옆으로 치워놓습니다. |

#### County — 자치구 → 자치군 — 1

'County' was rendered 자치구; corrected to 자치군.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/A1UniversityBookshelf/dialog/Start/text` | &lt;narrator&gt;본 저서의 유일한 목적은 아름다운 우리 틸트렌 자치구를 다섯 왕국 사이의 정당한 위치로 돌려놓는 것이다.&lt;/narrator&gt; | &lt;narrator&gt;본 저서의 유일한 목적은 아름다운 우리 틸트렌 자치군을 다섯 왕국 사이의 정당한 위치로 돌려놓는 것이다.&lt;/narrator&gt; |

#### Inquisition — 심문관 → 심문단 — 1

The organization 'Inquisition' was rendered as an individual 심문관; corrected to the order name 심문단.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/H1PrisonInquisitor/dialog/Next1/text` | 심문관에서 | 심문단에서 |

#### Cathedral — 공회당 → 성 셉티무스 대성당 — 3

'Cathedral' was mistranslated as 공회당; corrected.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/E3GeneralPalaceGeneral/dialog/Accept/text` | 성 셉티무스 공회당 | 성 셉티무스 대성당 |
| 2 | `notify/E3EndMission/props.texts/line0/text` | 성 셉티무스 공회당으로 | 성 셉티무스 대성당으로 |
| 3 | `element/E3GeneralPalaceGeneralClone/dialog/NoSkelmarAccept/text` | 성 셉티무스 공회당 | 성 셉티무스 대성당 |

#### Volley — → 일제 사격 — 1

The skill name was exposed as the English 'Volley'; translated to 일제 사격.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/E2R1CountessCastleMainLeader/dialog/SpecialSkill/text` | 이제 오르망스 자치군 어디서나 경비대의 전략 기술인 &lt;skill&gt;Volley&lt;/skill&gt;을 사용할 수 있습니다. | 이제 오르망스 자치군 어디서나 경비대의 전략 기술인 &lt;skill&gt;일제 사격&lt;/skill&gt;을 사용할 수 있습니다. |

#### 중계인 → 중개인 — 1

Corrected '중계인' to the standard '중개인' (broker).

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/G2SportHusband/dialog/Start/text` | 루스트 경기를 치른 후의 경기장을 보신 적 있습니까? 하라그에 있는 늪지가 더 괜찮게 보일 정도죠! 중계인 베른나가 내 땅을 빌리는 데 돈을 내지 않았다면, 저 녀석들은 발도 못 들여놨을 겁니다. | 루스트 경기를 치른 후의 경기장을 보신 적 있습니까? 하라그에 있는 늪지가 더 괜찮게 보일 정도죠! 중개인 베른나가 내 땅을 빌리는 데 돈을 내지 않았다면, 저 녀석들은 발도 못 들여놨을 겁니다. |

#### Figurehead suffix — 선수상 — 5

Unified figurehead (FigureHead) names with the 선수상 suffix, and fixed the wrong requirement text in the Hector quest.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `item/Siren` | 강철 세이렌 | 강철 세이렌 선수상 |
| 2 | `item/SirenT2` | 아케드 강철 세이렌 | 아케드 강철 세이렌 선수상 |
| 3 | `item/Ram` | 강철 양 | 강철 양 선수상 |
| 4 | `item/RamT2` | 아케드 강철 양 | 아케드 강철 양 선수상 |
| 5 | `element/B1CastleHaliosHector` | (요구문구) 아케드 강철 공성망치 | 아케드 강철 양 선수상 |

#### Other proper nouns — 1

Other proper-noun corrections.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/G1TrackersCampTracker2/props.goals/line0/props.helpTips/line2/text` | 추적 대가 이스코스에게 승리를 보고해야 합니다. | 추적 대가 이스토스에게 승리를 보고해야 합니다. |

### 4. Item / skill / status names — 66

Item, skill and status names shown in-game were corrected or smoothed out.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `item/TrackersLanguage/name` | 추적자의 요령 | 추적자의 언어 |
| 2 | `notify/WerewolfPrisoner/title` | ::name::이(가)변했습니다. | ::name::이(가) 변했습니다. |
| 3 | `item/HerbalBass/name` | 삼씨기름으로 재운 민물농어 | 삼씨기름으로 재운 농어 |
| 4 | `fiefMission/Mission_AddRelation_Medium/text.title` | 강도에서 강도단 야영지 파괴 | [::kingdomKind::]에서 강도단 야영지 파괴 |
| 5 | `fiefMission/Mission_RemoveRelation_Easy/text.title` | 운송마차에서 오는 운송마차 공격 | [::kingdomKind::]에서 오는 운송마차 공격 |
| 6 | `element/H1BeastTrackerCampTrackerMaster/npc.name` | 추적대가 테네본 | 추적 대가 테네본 |
| 7 | `tutorial/TutoPassiveFaction/title` | 진영 지속 기술 | 진영 패시브 기술 |
| 8 | `item/MutationGlowingIris/name` | 빛나는 붓꽃 돌연변이 | 빛나는 홍채 돌연변이 |
| 9 | `element/BanditLairRecruter/props.goals/line0/title` | 대장장이 대장정 | 대장장이 구인 |
| 10 | `counter/Conjurer/name` | Ill-부당이득 | 부당이득 |
| 11 | `place/E2R6Stables/world.name` | 오르망스 마사 | 오르망스 마구간 |
| 12 | `element/T1Blacksmith/props.goals/line0/title` | 준비된 망치 찾기 | 새 망치가 필요해 |
| 13 | `item/BraisedChicken/name` | 삶은 닭고기 | 닭고기 조림 |
| 14 | `item/SurveyorsSnack/name` | 소시지 빵 | 소시지 튀김 |
| 15 | `trait/TavernSleeper/name` | 막무가내 취향 | 꿀잠 체질 |
| 16 | `unitClass/MasteringPolearm/name` | 일반 착용자 | 기수병 |
| 17 | `skill/FugitiveBowLegion/name` | 폭력의 영향 | 격렬한 충격 |
| 18 | `skill/WerewolfGlowingIris/name` | 빛나는 붓꽃 | 빛나는 홍채 |
| 19 | `notify/NotifFiefdom/title` | DLC: The Fief | DLC: 영지 |
| 20 | `place/G1SpareVineyard/world.name` | 고리 포도원 | 루프 포도원 |
| 21 | `item/DeanClothes/name` | 학장의 조끼 | 학장의 망토 |
| 22 | `skill/Repositioning/name` | 재선정 | 재배치 |
| 23 | `skill/PowerZone/name` | 효력 구역 | 힘의 구역 |
| 24 | `status/BloodReserve/name` | 피의 결의 | 피의 비축 |
| 25 | `item/BackAccThiefLockpickDuration/name` | 공단 주머니 | 벨벳 주머니 |
| 26 | `skill/PowderKeg/name` | 가루 보관통 | 화약통 |
| 27 | `item/BeltAccPoisonDmgBonus/name` | 독성 보습제 | 독성 연고 |
| 28 | `skill/MudPipeTrigger/name` | 진흙투성이 피리 | 진흙 배관 |
| 29 | `item/PolearmLegendaryChampion23/name` | 예언가 | 군주 |
| 30 | `item/MeadPike/name` | 벌꿀 술 | 벌꿀술 |
| 31 | `skill/Pit04Battle01Skill02/name` | 마지막 활동 | 최후의 발악 |
| 32 | `groupType/Scholars/name` | 장학생 | 대학생 |
| 33 | `item/MintTisane/name` | 삼 차 | 삼차 |
| 34 | `trait/TavernWolf/name` | 감시인 | 감시견 |
| 35 | `element/E1TrackerCampTracker3/npc.name` | 사냥꾼 마우드 | 여자 사냥꾼 마우드 |
| 36 | `item/MaceUncoRoyalKnights/name` | 일품 마귀부리 망치창 | 일품 까마귀부리 망치창 |
| 37 | `item/HeavyHelmetRareBelerion/name` | 이라아 투구 | 제독의 투구 |
| 38 | `item/TrapperFondue/name` | 덫사냥꾼의 치즈퐁당 | 덫사냥꾼의 치즈퐁뒤 |
| 39 | `item/Edoran2Feast/name` | 검치호랑이 모듬 요리 | 검치호랑이 모둠 요리 |
| 40 | `item/BoatChest/name` | 넣기 | 선창 |
| 41 | `item/ResearchSanityNoWounds/name` | 비행 훈련 | 퇴각 훈련 |
| 42 | `startChoice/TroopPugilist/props.troopNames/line1/name` | 작은 배 거부단 | 쪽배도 없는 자들 |
| 43 | `skill/MudShot/name` | 진흙탕 싸움 | 진흙 화살 |
| 44 | `skill/Browser/name` | 강제 징수 | 채집가 |
| 45 | `skill/LightHelmetLegendaryChefHat/name` | 추가 도움 | 밥이 보약! |
| 46 | `status/Fervor/name` | 아두르 | 열정 |
| 47 | `item/Bass/name` | 민물농어 | 농어 |
| 48 | `item/RostedBass/name` | 민물농어구이 | 농어구이 |
| 49 | `item/Perch/name` | 농어 | 민물농어 |
| 50 | `item/BrothPerch/name` | 농어찌개 | 민물농어찌개 |
| 51 | `item/PerchCabbage/name` | 농어 양배추찜 | 민물농어 양배추찜 |
| 52 | `skill/SportGuard/name` | 남겨두기 | 자리 지키기 |
| 53 | `unitClass/Herald/name` | 사자 | 전령관 |
| 54 | `unitClass/PitRecruit7/name` | 사자 | 전령관 |
| 55 | `unitClass/MasteringSword/name` | 검사 | 검신 |
| 56 | `unitClass/MasteringBow/name` | 거장 | 신궁 |
| 57 | `unitClass/Axeman/name` | 전사 | 도끼전사 |
| 58 | `unitClass/Executioner/name` | 집행인 | 처형자 |
| 59 | `unitClass/MasteringMace/name` | 티탄 | 타이탄 |
| 60 | `unitClass/Sentinel/name` | 보초 | 초병 |
| 61 | `skill/BeltAccPoisonDmgBonus/name` | 독성 보습제 | 독성 연고 |
| 62 | `element/A1TrackersCampTracker2/npc.name` | 사냥꾼 $NAME | 여자 사냥꾼 $NAME |
| 63 | `element/B1TrackersCampTracker3/npc.name` | 사냥꾼 $NAME | 여자 사냥꾼 $NAME |
| 64 | `element/H1TrackersCampTracker2/npc.name` | 사냥꾼 $NAME | 여자 사냥꾼 $NAME |
| 65 | `element/T4terMarketplaceWomenGarussa/npc.name` | 가루사 사냥꾼 | 가루사 여자 사냥꾼 |
| 66 | `status/Poisoner/name` | 독발린 무기 | 독 발린 무기 |

### 5. Other mistranslations & sentence fixes — 267

Mistranslations, reversed meanings, wrong word choices and grammar errors in dialogue and descriptions.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `element/BanditLairBanditChief/dialog/Next/text` | 그래도 스트롬카프의 시장의 성에는 차지 않나 봅니다. | 그래도 스트롬카프의 시장에게는 성에 차지 않나 봅니다. |
| 2 | `item/CrossbowLegendaryChampion21/desc` | 하지만 엄청나게 성능이 좋지는 않습니다. | 하지만 이보다 더 무시무시할 정도로 효과적인 무기는 드뭅니다. |
| 3 | `element/A2LumberjackCaptain/dialog/Next1/text` | 이행하는 열쇠 | 이해하는 열쇠 |
| 4 | `element/E2R5BorderPostEdoran2Colonel/dialog/IntroAlt1/text` | 용병대를 죽이는 &lt;b&gt;족장&lt;/b&gt;이다! 너희 이름은 남작령 전역에 널리 알려졌지. 무슨 동기로 이 전쟁군주들을 살육했는지 모르지만, 너희가 구한 생명이 상상 이상으로 많다. | &lt;b&gt;족장&lt;/b&gt;을 죽인 용병대다! 너희 이름은 남작령 전역에 널리 알려졌지. 무슨 동기로 이 전쟁군주들을 살육했는지 모르지만, 너희가 구한 생명이 상상 이상으로 많다. |
| 5 | `element/G2BrothelOwner/dialog/Questioned2/text` | 그자는 자기 어머니의 중개인이 죽었을 때 여기에 왔어. 그다음엔 강도 몇몇이 와서 데려가더군. 무슨 말을 했는지는 확실하지 않지만, 크라운 얘기를 했어. 아주 큰 액수를... | 그자는 중개인이었던 자기 어머니가 죽었을 때 여기에 왔어. 그다음엔 강도 몇몇이 와서 데려가더군. 무슨 말을 했는지는 확실하지 않지만, 크라운 얘기를 했어. 아주 큰 액수를... |
| 6 | `element/ConfessionHate/dialog/StartAggressive_FM/text` | ::name::을(를) 완전히 때려눕혀 버려야겠습니다. | ::name::을(를) 완전히 때려눕혀 버려야겠어요. |
| 7 | `element/ConfessionHate/dialog/StartAggressive_FF/text` | ::name::을(를) 완전히 때려눕혀 버려야겠습니다. | ::name::을(를) 완전히 때려눕혀 버려야겠어요. |
| 8 | `element/IR1FiefRuinsIntendant/dialog/Next2/text` | 이 강도의 부하들을 그냥 받아들일 건가요? | 이 강도의 신하가 되는 것을 그냥 받아들일 건가요? |
| 9 | `element/A1SportScholar1/dialog/End3/text` | 수색을 중단하세요! 이 빌어먹을 것으로 전부 장난이었다는 사실이 증명됐네요. 아마 연구실 동창생 짓이겠죠... 올해만 벌써 세 번째라고요! | 수색을 중단하세요! 이 빌어먹을 코르크따개로 전부 장난이었다는 사실이 증명됐네요. 아마 연구실 동창생 짓이겠죠... 올해만 벌써 세 번째라고요! |
| 10 | `element/ConfessionNotEnoughFood/dialog/StartPragmatic_XX/text` | 빨리 모든 먹지 않으면 | 빨리 뭘 먹지 않으면 |
| 11 | `confessions/ConfessionNotEnoughFood/data/line3/introDialog/line0/text` | 빨리 모든 먹지 않으면 | 빨리 뭘 먹지 않으면 |
| 12 | `tutorial/TutoEngagement/texts/line1/desc` | 교전 중인 유닛은 교전 상대만 공격할 수 있으며, 높은 확률로 치명 피해를 줍니다. 다른 유닛으로도 이 점을 최대한 활용하세요! | 교전 중인 유닛은 교전 상대만 공격할 수 있으며, 높은 확률로 치명 피해를 입습니다. 다른 유닛으로도 이 점을 최대한 활용하세요! |
| 13 | `confessions/ConfessionNewPlaceDiscovered/data/line1/introDialog/line0/text` | [MX]가끔, 어딘가에서 멈춰서 정착하고 싶다는고 생각합니다. 그 지역의 용병이 되어 집을 짓고 관계를 맺을 수도 있겠죠... 돌아다니는 게 지겨워졌습니다. | [MX]가끔, 어딘가에서 멈춰서 정착하고 싶다고 생각합니다. 그 지역의 용병이 되어 집을 짓고 관계를 맺을 수도 있겠죠... 돌아다니는 게 지겨워졌습니다. |
| 14 | `element/E3CityHallPeasant3End/dialog/Start/text` | 의회가 구성되어 활동을 시작하는 대로, 연금술사들이 용병대를 무료로 치료하는 법안을 발의하겠습니다. 심지어 그 법안에 여러분 무리의 이름을 붙이겠습니다! | 의회가 구성되어 활동을 시작하는 대로, 약제사들이 용병대를 무료로 치료하는 법안을 발의하겠습니다. 심지어 그 법안에 여러분 무리의 이름을 붙이겠습니다! |
| 15 | `status/CaptureWanted/desc` | 수배된 유닛입니다. 사로잡아 &lt;b&gt;감옥&lt;/b&gt;으로 이송해야 합니다. 이 유닛은 부대에 합류하면 더 높은 확률로 달아납니다. | 수배된 유닛입니다. 사로잡아 &lt;b&gt;감옥&lt;/b&gt;으로 이송해야 합니다. 이 유닛은 부대에 합류하지 않으며 더 높은 확률로 달아납니다. |
| 16 | `status/CaptureWantedThief/desc` | 수배된 유닛입니다. 사로잡아 &lt;b&gt;소굴&lt;/b&gt;로 이송해야 합니다. 이 유닛은 부대에 합류하면 더 높은 확률로 달아납니다. | 수배된 유닛입니다. 사로잡아 &lt;b&gt;소굴&lt;/b&gt;로 이송해야 합니다. 이 유닛은 부대에 합류하지 않으며 더 높은 확률로 달아납니다. |
| 17 | `element/Fief_Audience57/dialog/Start/text` | 당신네 용병대는 도둑놈들이야! 우리 등을 쳐서 자기네들 배를 불릴 뿐만 아니라, 우리 물건을 제값보다 훨씬 비싸게 파니까! | 당신네 상인들은 도둑놈들이야! 우리 등을 쳐서 자기네들 배를 불릴 뿐만 아니라, 우리 물건을 제값보다 훨씬 비싸게 파니까! |
| 18 | `element/Fief_Audience64/dialog/Start/text` | 저 멍청한 늙은이 알브릭을 쫓아냈을 때, 당신네가 이 폐허를 경비대와 좋은 사람들로 가득한 또 하나의 왕국으로 바꿔 놓고 싶어 하는 줄 알았지... | 저 멍청한 늙은이 알브릭을 죽였을 때, 당신네가 이 폐허를 경비대와 좋은 사람들로 가득한 또 하나의 왕국으로 바꿔 놓고 싶어 하는 줄 알았지... |
| 19 | `element/T6PiratesTavern2Captain/dialog/Next2/text` | 옛날에 내 선원이었던 자가 테르크에 있어. 분명히 어느 선술집에서 내 뇌획물을 전부 낭비하고 있겠지. 저 겁쟁이들을 찾아낸 다음 반란을 일으킨 걸 후회하게 해주라고. | 옛날에 내 선원이었던 자가 테르크에 있어. 분명히 어느 선술집에서 내 노획물을 전부 낭비하고 있겠지. 저 겁쟁이들을 찾아낸 다음 반란을 일으킨 걸 후회하게 해주라고. |
| 20 | `confessions/ConfessionRandomFriend/data/line4/introDialog/line0/text` | [XX]다섯 왕국에서 최고의 용병대 부대가 되려면, 우린 절대로 갈라놓을 수 을 정도의 한 몸이 되어야 합니다. 이 낯선 이들이 가족이 되어야만 합니다! | [XX]다섯 왕국에서 최고의 용병대 부대가 되려면, 우린 절대로 갈라놓을 수 없을 정도의 한 몸이 되어야 합니다. 이 낯선 이들이 가족이 되어야만 합니다! |
| 21 | `element/FV2ForgeBody/dialog/Start/text` | 녹슨 갑옷이 무기를 감싸고 있습니다. 무기를 빼내는 건 대단한 일은 아니지만, 결단력 있는 동료가 해낼 만합니다. | 녹슨 갑옷이 무기를 감싸고 있습니다. 무기를 빼내는 건 만만찮은 일이지만, 결단력 있는 동료가 해낼 만합니다. |
| 22 | `element/E3BasilicaMichel/dialog/Mission2/text` | 여러분이 찾는 해답은 대사제 왼쪽 커튼 뒤에서 찾을 수 있습니다. 터널로 이어지는 계단 근처지요. | 여러분이 찾는 해답은 대사제 왼쪽 커튼 뒤에서 찾을 수 있습니다. 회랑으로 이어지는 계단 근처지요. |
| 23 | `item/MaceLegendaryCraftIR2/desc` | 하라그에서 널리 쓰이는 무기는 아니지만, 설계한 장본인은 사냥꾼보다 강도단일 확률이 높습니다. | 둔기는 하라그에서 널리 쓰이는 무기가 아니라서, 설계한 장본인은 사냥꾼보다 강도단일 확률이 높습니다. |
| 24 | `notify/BowLevel15/props.texts/line0/text` | 당신의 검 실력이 형제회에 있는 활 대가의 관심을 끌었습니다. 그 대가는 당신과 직접 만나서 이야기하고 싶어 합니다. | 당신의 활 실력이 형제회에 있는 무기 대가의 관심을 끌었습니다. 그 대가는 당신과 직접 만나서 이야기하고 싶어 합니다. |
| 25 | `confessions/ConfessionCaptainElectedHappy/data/line3/introDialog/line1/text` | [MF]::name::은(는) 좋은 대장이 될 겁니다. 그의 판단력을 믿거든요. 그렇긴 해도, 지도자로 제가 더 나을 수도 있지 않을까 하는 생각이 듭니다... | [MF]::name::은(는) 좋은 대장이 될 겁니다. 그녀의 판단력을 믿거든요. 그렇긴 해도, 지도자로 제가 그녀보다 더 나을 수도 있지 않을까 하는 생각이 듭니다... |
| 26 | `confessions/ConfessionCaptainElectedHappy/data/line3/introDialog/line3/text` | [FF]::name::은(는) 좋은 대장이 될 거예요. 그의 판단력을 믿거든요. 그렇긴 해도, 지도자로 제가 더 나을 수도 있지 않을까 하는 생각이 드네요... | [FF]::name::은(는) 좋은 대장이 될 거예요. 그녀의 판단력을 믿거든요. 그렇긴 해도, 지도자로 제가 그녀보다 더 나을 수도 있지 않을까 하는 생각이 드네요... |
| 27 | `element/SergentLaheartCastel/dialog/Next2/text` | 이들 무리에서 적어도 두 명을 설득하여 | 이들 무리 중 적어도 두 무리를 설득하여 |
| 28 | `element/T7HallBandit/dialog/CountessAlt2/text` | 라이시아를 보십시오. 마을을 해방한 건 지역 주민과 강도단과 용병대였습니다. 오직 용병대만 그곳이 해방되는 걸 보고 싶어 했습니다! | 라이시아를 보십시오. 마을을 해방한 건 지역 주민과 강도단과 용병대였습니다. 오직 경비대만이 여백작이 풀려나길 바랐습니다! |
| 29 | `skill/SpeciesSurvival/desc` | 같은 종의 두 유닛이 해당 기술을 보유한다면, 휴식 후 일정 확률로 다른 유닛을 재생하고 부활합니다. | 같은 종의 두 유닛이 해당 기술을 보유한다면, 휴식 후 일정 확률로 번식하여 새로운 유닛을 낳습니다. |
| 30 | `element/PriestLoreT2/dialog/Start/text` | 제루의 일곱째 아들이자 빛의 신앙 창시자인 성 셉티무스께 헌정된 예배당입니다. | 제루의 일곱째 아들이자 우리의 인도자이며 빛의 신앙 창시자인 성 셉티무스께 헌정된 예배당입니다. |
| 31 | `element/B1ForsakenVillageMercenariesLeader/dialog/Next1/text` | 제 무기하고요 | 제 팔하고요 |
| 32 | `element/H1GhostPackCampTrackerGroupClone/dialog/Next2/text` | 공격하기 전에 | 끌어들이기 전에 |
| 33 | `element/T6MarketplaceGuard1/dialog/Give3/text` | 읽은 게 있다면 뭐든 읽어주셨으면 더욱 감사하겠어요. | 읽은 게 있다면 그 내용은 잊어주셨으면 더욱 감사하겠어요. |
| 34 | `element/E2R2BanditsCampBandit/dialog/Next2/text` | 나나 우리 녀석들은 그런 시련을 겪게 한 스켈마르 놈들이 반드시 대가를 치르게 할 거야! 우리가 어떻게 당신네에 도움이 될지 말만 해! | 나와 우리 녀석들은 그런 시련을 겪게 한 스켈마르 놈들이 반드시 대가를 치르게 할 거야! 우리가 어떻게 당신네에게 도움이 될지 말만 해! |
| 35 | `element/G1ScapegoatHamletFarmer1/dialog/Farmer1/text` | 폭력배을 | 폭력배를 |
| 36 | `element/B1FortSmugglers4/dialog/Next2/text` | 생존자들이 밀수업자를 찾지 못했다면, 전 바다 밑바닥에서 다른 사람들과 만났을 겁니다. | 생존자들이 밀수업자 무리를 만들지 않았다면, 전 바다 밑바닥에서 내 동족과 만났을 겁니다. |
| 37 | `element/SawmillSlaveownerLeaderOutdoor/dialog/Negociate/text` | 신앙심이 깊다는 걸 증명해야 | 성의를 증명해야 |
| 38 | `group/G1DesignedMission3Group2/props.bountyDesc` | 실종된 대가를 | 실종된 장인을 |
| 39 | `element/TowerBlacksmithBlacksmith/dialog/Start/text` | 놈들을 저를 | 놈들은 저를 |
| 40 | `element/E3BasilicaCardinal2/dialog/Next1/text` | 목표로 삼는 건 | 본보기로 삼는 건 |
| 41 | `element/A1MountainCaveInquisitorStables/dialog/Start/text` | 드롬바흐에서 눈의 심판에 희생된 자들은 그래도 마땅했습니다. | 드롬바흐에서 눈의 심판에 희생된 자들은 그래도 마땅했을 가능성이 큽니다. |
| 42 | `element/H1DesignedMission1Leader/dialog/Next1/text` | 우린 이 빌어먹을 대륙의 모든 주와 나라에서 여러분 같은 망할 놈들을 죽였습니다! | 우린 이 빌어먹을 대륙의 모든 주와 자치군에서 여러분 같은 망할 놈들을 죽였습니다! |
| 43 | `skill/BeltAccLegendaryMysteriousEmblem/desc` | 이번 라운드에 유닛이 공격받지 않고 턴을 마치면, [Invisible] 상태가 됩니다. | 이번 라운드에 유닛이 공격하지 않고 턴을 마치면, [Invisible] 상태가 됩니다. |
| 44 | `element/B1CampSmugglersYoung3/dialog/Start/text` | 불을 꺼뜨리지 않을 수만 있다면 | 불을 피울 수만 있다면 |
| 45 | `item/FiefProfessorClothes/desc` | 오직 평생을 현장 연구에 몸담겠다고 맹세한 학자만이 입을 수 있는 의상입니다. | 오직 평생 현장 연구를 하지 않겠다고 맹세한 학자만이 입을 수 있는 의상입니다. |
| 46 | `skill/SharpSupport/desc` | 인접한 아군에게 적이 근접전으로 공격할 마다, 매번 해당 적에게 [DMG]를 줍니다. | 인접한 아군이 적의 근접 공격을 받을 때마다, 해당 적에게 [DMG]를 줍니다. |
| 47 | `status/AttackStanceChallenge/desc` | 유닛의 도전으로 | 유닛은 라운드 동안 공격 자세의 효과를 발동시켜야 합니다. |
| 48 | `element/B1LibraryCaveScholar1/dialog/Alarm/text` | 우리가 하는 일이 영원히 남으리라고 생각합니까? | 우리가 하는 일이 부도덕하다고 생각합니까? |
| 49 | `element/E2R4HideoutBurgomaster/dialog/VillageAccepted/text` | 아주 좋소. 마을 밖에서 만납시다. 당신네를기다렸다가 공격을 감행하겠소. | 아주 좋소. 마을 밖에서 만납시다. 당신네를 기다렸다가 공격을 감행하겠소. |
| 50 | `skill/IR2RuinsSkill_Sword2H/desc` | 유닛에게 을 [DMG]를 줍니다. | 유닛에게 [DMG]를 줍니다. |
| 51 | `fiefLaw/Rehabilitate/desc` | 그다음 해당 포로를 할 수 있습니다. | 그다음 해당 포로를 영입할 수 있습니다. |
| 52 | `bonus/A2_WerewolfApplyTerror/desc` | 싸움을 시작할 때, 무작위 적 유닛이 [Werewolf] 한 마리당 [LatentTerror]을(를) 얻습니다. | 싸움을 시작할 때, 변신한 [Werewolf] 한 마리당 무작위 적 유닛이 [LatentTerror]을 얻습니다. |
| 53 | `element/A1CannibalCaveWifeClone/dialog/Start/text` | 용병대가 오시다니! 저 좀 도와주세요! 강도단이 저희 남편을 덮여서... | 용병대가 오시다니! 저 좀 도와주세요! 강도단이 저희 남편을 덮쳐서... |
| 54 | `element/A1RuinsRoom5BookDoor/dialog/Start/choices/line1/props.disableReason` | 무리에 사이로 빠져나갈 수 없을 만큼 큰 동물이 한 마리 이상 있습니다. | 무리 사이로 빠져나갈 수 없을 만큼 큰 동물이 한 마리 이상 있습니다. |
| 55 | `element/H1DesignedMission1Leader/dialog/Start/text` | 용병대가 더 온 겁니까? 군단에서 우릴 쫓으라고 보냈던 사람들이 여러분밖에 없는 줄 아십니까? | 용병대가 더 온 겁니까? 군단에서 우릴 쫓으라고 보냈던 사람들이 여러분이 처음인 줄 아십니까? |
| 56 | `fiefEvent/Fief_Audience24Event03/desc` | 결국 추적자들은 나의 도움 없이 유령 무리를 물리칠 수 있었습니다. | 결국 추적자들은 여러분의 도움 없이 유령 무리를 물리칠 수 있었습니다. |
| 57 | `element/E2R1CountessCastleMainEnd2Burgomaster/dialog/Start/text` | 난 소란에 휘말리지 않으려고 텔라를 떠나 섬 남작령으로 가기로 했소. | 난 소란을 피하려고 텔라를 섬 남작령에 맡기기로 했소. |
| 58 | `element/Tavern_Choice_37/dialog/Start/text` | 비싸고요 | 저렴하고요 |
| 59 | `element/S1BlackmarketBandit1/dialog/Start/text` | 예술가지 | 예술가이지 |
| 60 | `element/A2StablesSettingManager/props.goals/line0/props.helpTips/line0/text` | 탈출한 조랑말들을 라이겔에서 찾아 마구간으로 다시 데려가야 합니다. | 탈출한 조랑말 세 마리를 라이겔에서 찾아 마구간으로 다시 데려가야 합니다. |
| 61 | `skill/InspiringPresence/desc` | 턴이 끝날 때, 인접한 아군에게 [Deflection]을 부여합니다. | 턴이 끝날 때, 인접한 교전 중인 아군에게 [Deflection]을 부여합니다. |
| 62 | `element/G2SmallChurchCryptLeaderPrison/dialog/Start/text` | 다시 한번 감사드립니다. 저였다면, 굉장한 압박감을 느꼈을 겁니다. | 다시 한번 감사드립니다. 여러분이 아니었다면, 제 목에 올가미가 씌워졌을 겁니다. |
| 63 | `element/Fief_Audience25Bis/dialog/Start/choices/line2/props.tipText` | 병이 퍼지는 것을 막고자 병자들 탓을 합니다. | 병이 퍼지는 것을 막으려면 병자들을 처리해야 합니다. |
| 64 | `element/Tavern_Consequence_39_4/dialog/TavernEvent/text` | 손님께 내간 돼지고기구이에서 먹음직스러운 육즙이 흘러나왔습니다! | 손님께 내온 돼지고기구이에서 먹음직스러운 육즙이 흘러나왔습니다! |
| 65 | `element/A2FarmAsylumBrotherhood2/dialog/Start/text` | 형제회에서는 보통 공로를 따로 인정하지 않지만, 이번은 다릅니다. | 형제회에서는 보통 외상으로 해 주지 않지만, 이번은 다릅니다. |
| 66 | `item/ApothecaryBelerionClothes/desc` | 약제사들이 두르는 스카프는 자신이 속한 계층을 나타냅니다. | 약제사들이 두르는 스카프는 자신이 속한 단체를 나타냅니다. |
| 67 | `item/HeavyHelmetCommonRoyalKnights/desc` | 머리덮개에 장식된 악마 같은 미소는 짐승의 미소와는 다른 것입니다. | 머리덮개에 장식된 악마 같은 미소는 짐승의 미소와 다를 바 없습니다. |
| 68 | `element/E2R5BorderPostEdoran2SettingManager/props.goals/line0/props.helpTips/line1/text` | 마이앙스 남작령에서 투기장을 점령한 족장에게 맞서야 합니다. | 마이앙스 남작령의 점령된 지역들에서 족장들에게 맞서야 합니다. |
| 69 | `element/WorldManager/dialog/MissionDescSkill15Mace/text` | 둔기 대가를 만나서 새로운 검술 전문화를 해제해야 합니다. | 무기 대가를 만나서 새로운 둔기 전문화를 해제해야 합니다. |
| 70 | `skill/MediumHelmetLegendarySealord/desc` | 유닛이 적 하나를 처치할 때마다, ::value1::라운드 동안 [Intimidated] 상태가 됩니다. | 이 유닛이 적 하나를 처치할 때마다, ::value1::라운드 동안 모든 적이 [Intimidated] 상태가 됩니다. |
| 71 | `status/FreneticSequenceStatus/desc` | 유닛이 [MaxHealth]의 ::percent_value::를 잃으면, 다음번에 &lt;b&gt;광란의 사슬&lt;/b&gt;을 씁니다. | 이 유닛이 다음번에 &lt;b&gt;광란의 사슬&lt;/b&gt;을 사용할 때 [MaxHealth]의 ::percent_value::를 잃습니다. |
| 72 | `element/H1TrialPriest1/dialog/EndDruids/text` | 그자가 동료들을 죽인 범인이지 밝혀내야만 합니다. | 그자가 동료들을 죽인 범인인지 밝혀내야만 합니다. |
| 73 | `element/G1BeastChildrenCampChild2/dialog/Next2/text` | 그러니까, 음... 저희 야영지에 잘 오셨습니다. 저희 야영지에 잘 오셨어요. | 그러니까, 음... 저희 야영지에 잘 오셨습니다. 함께 식사라도 하시죠. |
| 74 | `element/Tavern_Choice_24/dialog/Next1/choices/line0/props.tipText` | 아주 진지하고 약간은 진지한 종교극을 선택합니다. | 아주 진지하고 약간은 지루한 종교극을 선택합니다. |
| 75 | `element/FiefdomThroneRoomMilician2/dialog/Start/text` | 민병대가 관중들이 차분하게 달아나도록 조치합니다. | 민병대가 알현이 원활하게 진행되도록 조치합니다. |
| 76 | `element/G2HoevendorpAbodeSonRoomCrate/dialog/Start/text` | 작은 돈 상자는 퍼즐 장치 봉인되어 있습니다. | 작은 돈 상자는 퍼즐 장치로 봉인되어 있습니다. |
| 77 | `element/H1SmugglerLairCave2ChestA2/dialog/Note/text` | 폭탄을 알아채지 못했어! 발명가가 우릴 감쪽같이 속인 거야! | 폭탄 하나가 없어졌어! 발명가가 우릴 감쪽같이 속인 거야! |
| 78 | `element/ConfessionCompanionDeath/dialog/Choices/choices/line4/props.tipText` | [XF]::name::의 죽음이 처벌받지 않고 그냥 넘어가는 일이 없게 하겠다고 그의 무덤에 맹세합니다 | [XF]::name::의 죽음이 처벌받지 않고 그냥 넘어가는 일이 없게 하겠다고 그녀의 무덤에 맹세합니다 |
| 79 | `item/BeltAccBoarding/desc` | 뱃멀미를 극복하는 데는 빠르게 럼주 하는 방법만 한 게 없습니다. | 뱃멀미를 극복하는 데는 빠르게 럼주 한 잔 하는 방법만 한 게 없습니다. |
| 80 | `element/H1BlackmarketReferee/dialog/Renounce/text` | 떠나지 마십시오! 관중들이 이미 관중에서 기다리고 있습니다! | 떠나지 마십시오! 관중들이 이미 관중석에서 기다리고 있습니다! |
| 81 | `trait/TavernReinforcements/desc` | 근무 중인 양조사와 주방 보조 한 명마다 편안이 ::value:: 증가합니다. | 근무 중인 양조사와 주방 보조 한 명마다 보안이 ::value:: 증가합니다. |
| 82 | `element/WorldmapSettingManager/dialog/VillagersEnd2/text` | *안식처* 습격에서 시장과 합류합니다. | 여시장과 함께 *안식처* 습격에 합류합니다. |
| 83 | `element/Fief_Audience44/dialog/Next2/choices/line1/props.tipText` | 부대가 직접 | 부대가 직접 무임승차자들을 처리합니다. |
| 84 | `skill/PrimalWrath/props.descPassiveGroup` | [GROUPTYPE]: 유닛이 [Surrounded] 상태가 아니라면, [Fury] 상태가 됩니다. | [GROUPTYPE]: 유닛이 교전 중이 아니고 [Surrounded] 상태도 아니라면, [Fury] 상태가 됩니다. |
| 85 | `skill/PitH1_StormSpawner/desc` | 각 라운드가 끝날 때 | 각 라운드가 끝날 때 폭풍이 휘몰아칩니다. |
| 86 | `element/Brigands8_Leader/dialog/Start/text` | 아, 용병대로군! 느긋하게 산책이나 할까? | 아, 용병대로군! 느긋하게 산책이라도 나온 거야? |
| 87 | `status/ReadyRanked/desc` | 다음 공격에서 [CritHitPercent]이 보장되며 [DamageBonusPercent]이 [ATTR_0]%% 증가합니다. | 다음 공격에서 [CritHitPercent]이 보장되며 [DamageBonusPercent]이 [ATTR_0]% 증가합니다. |
| 88 | `element/FiefdomThronePony/dialog/Start/text` | 라벤더 장군은 한 명도 빠짐없이 모든 관중의 마음을 사로잡습니다. | 라벤더 장군은 단 한 번의 접견도 거르지 않습니다. |
| 89 | `skill/Transience/desc` | 유닛이 교전하지 않는는 동안, [Protection] 상태가 됩니다. | 유닛이 교전하지 않는 동안, [Protection] 상태가 됩니다. |
| 90 | `confessions/ConfessionCaptainElectedHappy/data/line2/choices/line0/texts/line0/text` | ㅍ[XX]이렇게 딱 맞는 인재를 자리에 앉히신 성 제루께 감사를! | [XX]이렇게 딱 맞는 인재를 자리에 앉히신 성 제루께 감사를! |
| 91 | `status/SpectralWrath/desc` | 유닛에게 적용된 [Terror] 하나당 [DamageBonusPercent]이 ::percent_value:: 감소합니다. | 유닛에게 적용된 [Terror] 하나당 [DamageBonusPercent]이 ::percent_value:: 증가합니다. |
| 92 | `item/TraderManual/desc` | 물건을 누구에게 어땋게 팔아야 하는지 알려줍니다. | 물건을 누구에게 어떻게 팔아야 하는지 알려줍니다. |
| 93 | `element/Inquisitor/dialog/Question3/text` | 다음 중 존재하지 않은 성인은 누구입니까? | 다음 중 존재하지 않는 성인은 누구입니까? |
| 94 | `skill/OpportunityStrategy/desc` | 기회의 공격 [DamageBonusPercent]이 ::value1::% 증가합니다. | 기회 공격 [DamageBonusPercent]이 ::value1::% 증가합니다. |
| 95 | `element/S1SportPonyLeader/dialog/Start/text` | 이번 경기의 상금은 내 차지다! | 이번 경기 상품이 먹혀버릴 판이야! |
| 96 | `skill/TentacleObject/desc` | 바다 큰뱀이 바다로 기어 오릅니다. | 바다 큰뱀이 배에 매달려 있습니다. |
| 97 | `element/Fief_Audience26/dialog/Next2/choices/line2/props.tipText` | 그냥 실종 건수가 하나 더 는 것뿐입니다. | 그냥 실종 건수가 하나 더 느는 것뿐입니다. |
| 98 | `item/TrackersLanguage/desc` | 추적자가 부대에 대해 잘 알보 금방 알아봅니다. | 추적자들은 부대를 잘 알고 알아봅니다. |
| 99 | `element/E3TrainingCampSister/dialog/Start/text` | 폭도 세 명이라니! 그것도 오늘 하루에만! | 폭동이 세 건이라니! 그것도 오늘 하루에만 세 건이라니! |
| 100 | `bonus/KnowledgeExperienceMalus/desc` | 획득하는 지식 경험치가 ::percent:: 증가합니다. | 획득하는 지식 경험치가 ::percent_value:: 감소합니다. |
| 101 | `bonus/InfluencePower/desc` | 유닛에게 적용된 효과 하나당 [DamageBonusPercent]이 ::percent_value:: 감소합니다. | 유닛에게 적용된 효과 하나당 [DamageBonusPercent]이 ::percent_value:: 증가합니다. |
| 102 | `skill/AnimAccCorrosion/desc` | [Armor]에 가해지는 ::value1::이 [DamageBonusPercent]% 증가합니다. | [Armor]에 가해지는 [DamageBonusPercent]가 ::value1::% 증가합니다. |
| 103 | `skill/ThaumaturgeExplosion/desc` | 범위 안의 유닛에게 을 [DMG]를 줍니다. | 범위 안의 유닛에게 [DMG]를 줍니다. |
| 104 | `notify/NotifyRelationShipSnoring/props.texts/line0/text` | &lt;b&gt;::name1::&lt;/b&gt;은(는) &lt;b&gt;::name2::&lt;/b&gt;의 코골이가 거슬립니다. | &lt;b&gt;::name2::&lt;/b&gt;은(는) &lt;b&gt;::name1::&lt;/b&gt;의 코골이가 거슬립니다. |
| 105 | `element/IR2LakeTrackerWolf/dialog/Start/text` | 강인한 여성으로, 최고의 기량을 지녔습니다. | 최상의 상태의 암늑대입니다 |
| 106 | `element/E2R5SkelmarDefenderLeader/dialog/Start/choices/line0/props.tipText` | 아티아의 투가장에 들어갑니다. | 아티아의 투기장에 들어갑니다. |
| 107 | `status/SportLocalTeam/desc` | 모든 기술 역할 +::percent_value:: | 모든 기술 판정 +::percent_value:: |
| 108 | `element/Fief_Audience49/dialog/Start/choices/line1/props.tipText` | 장군처럼 임명합니다. | 장군으로 임명합니다. |
| 109 | `bonus/EasyForge/desc` | 수렵 채집이 더 쉬워집니다. | 단조가 더 쉬워집니다 |
| 110 | `skill/SportAssist/desc` | 아군 한 명을 고릅니다. | 아군 한 명을 일으킵니다 |
| 111 | `status/CommanderRage/desc` | 날아라, 멍청이들아... | 도망쳐라, 멍청이들아... |
| 112 | `element/G2BrothelDoorWood/dialog/Lyderic/text` | 도와줘! 아무도 없어요! | 도와주세요! 아무도 없나요?! |
| 113 | `element/ConfessionDrownedRival/dialog/Choices/choices/line1/props.customTxt` | 자랑스러워하기 | 칭찬하기 |
| 114 | `bonus/R2TowerDayWatch/props.title` | 야간 경계 | 주간 경계 |
| 115 | `icon/DLC_Fief/text` | The Fief | 영지 |
| 116 | `element/ConfessionArenaWin/dialog/StartCompassionate_XX/choices/line0/props.customTxt` | 설득하기 | 만류하기 |
| 117 | `icon/DLC_Belerion/text` | Pirates of Belerion | 벨레리온의 해적 |
| 118 | `icon/OutlawsCancel/desc` | 크라운을 사용하여 자신을 놓아주도록 무리를 설득합니다. | 크라운과 영향력을 사용하여 자신을 놓아주도록 무리를 설득합니다. |
| 119 | `icon/BoatSail/text` | 항해 | 돛 |
| 120 | `region/Alazar_Aneding/setting.desc` | 난민들은 에도란의 이웃 왕국으로 피난을 갔습니다. | 난민들은 에도란 왕국을 떠나 피난을 갔습니다 |
| 121 | `element/A1SlavesTrackersRewardLeader/dialog/Next1/text` | 이 순찰대는 낚시터 쪽으로 달려가고 있었습니다. 우리가 먼저 공격하는 수밖에 없었습니다. 안 그랬다간 놈들이 곧바로 붙잡아 노예로 만들었을 테니까요. | 이 순찰대는 낚시터 쪽으로 달려가고 있었습니다. 우리가 먼저 공격하는 수밖에 없었습니다. 안 그랬다면 놈들이 여러분이 노예들을 풀어주는 현장을 덮쳐, 그 노예들을 도로 데려갔을 테니까요. |
| 122 | `element/StromkappMerchant2/dialog/Start/text` | 그렇다고 자기 힘으로 아무것도 못 한다는 뜻은 아니잖습니까! | 그렇다고 제멋대로 아무거나 가져가도 된다는 뜻은 아니잖습니까! |
| 123 | `element/B1BoatGhostCabinPlagueRiddenGroup/dialog/Start/text` | 요새에 역병 감염자가 우글거립니다! | 선창에 역병 감염자가 우글거립니다! |
| 124 | `element/T6TavernPirate1/dialog/End5/text` | 홀연히 사라졌어 | 홀연히 다시 나타났어 |
| 125 | `element/E2R4HideoutBurgomaster/dialog/Start/text` | 여러분이 이전에 본 게 남은 라이시아 전부요. | 여러분 앞에 보이는 게 라이시아에 남은 전부요. |
| 126 | `element/E2R6LighthouseSigurdrClone/dialog/Start/text` | 요른께서 완전히 나를 받으시길. | 요른이시여, 맙소사! |
| 127 | `element/E3MarketPeasantLeader/dialog/Quest1/text` | 수상쩍은 낌새는 없어. 접착제를 쓴 흔적도 없고. 놈들이 한 게 아니야. | 비린내 나는 것도 없어. 접착제를 쓴 흔적도 없고. 놈들이 한 게 아니야. |
| 128 | `element/G1TapestryFarmMan1/dialog/Start/text` | 왜죠? 왜 나죠? 왜 오늘, 내가 이제 부자가 될 거로 생각한 순간에! 왜 운명은 나에게 이토록 가혹한 거죠? | 왜죠? 왜 나죠? 왜 오늘, 내가 이제 부자가 될 거라고 생각한 순간에! 왜 운명은 나에게 이토록 가혹한 거죠? |
| 129 | `element/G1HeillmarCastelCorene/dialog/Next2/text` | 이제 당신이 교수형에 처하는 걸 보고 싶지는 않지만, 참는 데도 한계는 있어. | 이제 당신이 교수형에 처해지는 걸 보고 싶지는 않지만, 참는 데도 한계는 있어. |
| 130 | `element/MinstrelT3/dialog/SpecialItems/choices/line1/props.tipText` | 포도주 양조업자들은 불안이 커지자 직접 부대에 들어가 자기들 손으로 정의를 구현하기로 했습니다. | 포도주 양조업자들은 불안이 커지자 힘을 합쳐 자기들 손으로 정의를 구현하기로 했습니다. |
| 131 | `element/MinstrelT3/dialog/Scapegoat/text` | 포도주 양조업자들은 불안이 커지자 직접 부대에 들어가 자기들 손으로 정의를 구현하기로 했습니다. | 포도주 양조업자들은 불안이 커지자 힘을 합쳐 자기들 손으로 정의를 구현하기로 했습니다. |
| 132 | `element/G2CompanionHeadquarterMaitredArme/dialog/Sword1/text` | 사람들이 그러는데, 여러분이 검을 쓰는 실력으로는 최고라더군요! 정말이지 여러분처럼 그렇게 우아하고 효과적으로 검을 쓰는 검사는 처음 봤다면서요! | 사람들 말로는 너희가 검 쓰는 솜씨로는 최고라더군! 그렇게 우아하고 효과적으로 검을 쓰는 검사는 처음 봤다면서... 물론 이 몸만 빼고 말이지! |
| 133 | `element/G2CompanionHeadquarterMaitredArme/dialog/Censer2/text` | 한계가 없는 관대함과 저 매력적인 사서들에 대한 애정에서, 굳이 고쳐주지 않기로 했다. 아니면! 어마어마한 지식으로, 너희를 나의 빛나는 명성에 걸맞은 마법사로 만들어 줄 수도 있지. | 나의 한없는 관대함, 그리고 저 매력적인 사서들에 대한 애정을 봐서, 그들의 말을 굳이 바로잡아 주진 않기로 했어. 아니, 그보다 더 좋은 게 있지! 나의 어마어마한 지식으로, 너희를 너희의 빛나는 명성에 걸맞은 비술사로 만들어 주겠어! |
| 134 | `element/G2MarketplaceGuardLeader/dialog/Convinced2/text` | 하지만, 경계를 허술히 해서는 안 된다. &lt;narrator&gt;시민협회&lt;/narrator&gt;라는 선동 조직이 이 부근을 돌아다니며 보통 사람의 기본적인 본능을 자극하고 있기 때문이다. | 하지만, 경계를 늦출 순 없다. &lt;narrator&gt;시민협회&lt;/narrator&gt;라는 선동 조직이 이 부근을 돌아다니며 서민들의 천한 본능을 부추기고 있기 때문이다. |
| 135 | `element/H1BeastTrackerCampTrackerMaster/dialog/Next2/text` | 조심하십시오. 추적자 형제회는 선의를 위해 루데른에서 창립되었습니다. 이곳에는 무리 괴물이 마구 퍼져 있습니다. | 조심하십시오. 추적자 형제회가 루데른에서 창립된 데에는 이유가 있습니다. 이곳에는 괴물 무리가 마구 날뛰고 있습니다. |
| 136 | `element/H1BeastTrackerCampTrackerMaster/dialog/Wait1/text` | 조심하십시오. 추적자 형제회는 선의를 위해 루데른에서 창립되었습니다. 이곳에는 무리 괴물이 마구 퍼져 있습니다. | 조심하십시오. 추적자 형제회가 루데른에서 창립된 데에는 이유가 있습니다. 이곳에는 괴물 무리가 마구 날뛰고 있습니다. |
| 137 | `element/H1BorderBridgeGuard1/dialog/Next2/text` | 돌아가라, 외부인. 너희에겐 짐승을 대면할 만할 자질이 없다. | 돌아가라, 외부인. 너희에겐 짐승을 대면할 만한 자질이 없다. |
| 138 | `element/FishingRodIR2/dialog/ActionName/text` | 물고기 | 낚시 |
| 139 | `item/MediumArmorLegendaryChampionArenaA2/desc` | 알라자르 병사가 입은 누빔갑옷을 본뜨긴 했지만, 알프리드가 자만의 스타일을 더해 만든 갑옷입니다. | 알라자르 병사가 입은 누빔갑옷을 본뜨긴 했지만, 알프리드가 자신만의 스타일을 더해 만든 갑옷입니다. |
| 140 | `item/LightHelmetLegendaryArenaIR1/desc` | 투기장 기준에 맞게 개조한 철제차양 투구입니다. | 투기장 기준에 맞게 개조한 베레모입니다. |
| 141 | `item/CrimePathKey5/desc` | 머리 부분이 소용돌이무늬를 묘사하는 열쇠입니다. | 머리 부분이 두루마리를 묘사하는 열쇠입니다. |
| 142 | `item/AuriqueRigT2/desc` | 정신력으로 후미돛에 안정성과 신뢰성을 더합니다. | 활대가 후미돛에 안정성과 신뢰성을 더합니다. |
| 143 | `item/SimpleBream/desc` | 벨레리온 가정집마다 각기 나름의 도미 튀김 요리 법이 있습니다. | 벨레리온 가정집마다 각기 나름의 도미 튀김 요리법이 있습니다. |
| 144 | `item/HypericumTisane/desc` | 삼림지에서 잘 때 전설의 땅이 말로만 있는 전설이 아니기를 기원하며 마시는 약초차입니다. | 삼림지에서 잘 때 전설적인 효능이 말로만 있는 전설이 아니기를 기원하며 마시는 약초차입니다. |
| 145 | `item/PitFoeWeaponBow/desc` | 꽤 진짜처럼 보이게 은색으로 칠해진 문장 한두 개가 달려 있는 데 비해, 정작 만들어진 나무는 평범한 활입니다. | 은색 페인트를 한두 겹 칠해 꽤 진짜처럼 보이지만, 정작 이 활은 평범한 나무로 만들어졌습니다. |
| 146 | `item/AlazarLanternT2/desc` | 등불의 구조를 밝힘으로써, 동료들은 연료를 더 많이 채울 수 있는 공간을 만들었습니다. | 등불의 구조를 가볍게 함으로써, 동료들은 연료를 더 많이 채울 수 있는 공간을 만들었습니다. |
| 147 | `confessions/ConfessionArenaWin/data/line2/choices/line1/texts/line0/text` | [MX]모두에게 안심하라고 합니다 | [MX]모두에게 안심을 구합니다 |
| 148 | `confessions/ConfessionNoAnimal/data/line2/choices/line0/texts/line0/text` | [XX]결정에 의문을 품습니다 | [XX]대장의 리더십에 의문을 품습니다 |
| 149 | `confessions/ConfessionSkelmarPrisoner/data/line1/introDialog/line0/text` | 저 괴물은 밧줄로 묶어 놔야 합니다. | 저 괴물은 교수형에 처해져야 합니다 |
| 150 | `confessions/ConfessionComfortableCamp/data/line3/choices/line0/texts/line0/text` | [XX]마음에 걸리지만, 별 문제 안 될 거라고 스스로 이해합니다. | [XX]짐이 무겁긴 하지만, 별 문제 안 될 거라고 스스로 이해합니다. |
| 151 | `skill/BurningPowder/desc` | 범위 안의 유닛에게 [Burning]으로 [DMG]를 줍니다. 휴식까지 [Burning]을 적용합니다. | 범위 안에서 [Burning]이 걸린 유닛에게 [DMG]를 줍니다. [Burning]이 없는 나머지 유닛에게 [Burning]을 적용합니다. |
| 152 | `skill/BeeArea/desc` | 모기떼 | 벌 떼 |
| 153 | `skill/GhostLeaderRevenge/desc` | 아군 동물이 죽으면, 유닛이 죽을 때 [GhostLeaderRevenge]을(를) 얻습니다. | 아군 동물이 죽으면, 유닛이 [GhostLeaderRevenge]를 얻습니다. |
| 154 | `skill/ThickBoarSkin/desc` | 최대 [Health]이 ::value1::% 미만이면 받는 피해가 0으로 감소합니다. 라운드가 끝날 때, 적용된 [Poison], [Bleeding], [Burning] 효과가 모두 제거됩니다. | 받는 피해가 최대 [Health]의 ::value1::% 미만이면 피해가 0으로 감소합니다. 라운드가 끝날 때, 적용된 [Poison], [Bleeding], [Burning] 효과가 모두 제거됩니다. |
| 155 | `fiefEvent/Mandate_Blacksmith/consequences.effects/line0/desc` | ::target2:: 지구 안의 건물 생산이 ::target:: 감소합니다. | ::target2:: 지구 안의 건물로 인해 ::target:: 생산이 감소합니다. |
| 156 | `element/G2CompanionHeadquarterMaitredArme/dialog/Mace1/text` | 다섯 왕국에 소문이 들불처럼 번지고 있지. 둔기를 다루는 솜씨를 두고 곡예사들 사이에 논쟁이 끊임없이 이어지고 있다네! 몇몇 쉽사리 흥분하는 이들은 자네와 나를 비교하기까지 한다니까! 하하! 다들 농담도 잘하지! | 다섯 왕국에 소문이 들불처럼 번지고 있어. 너희가 둔기를 다루는 솜씨는 곡예사들 사이에서도 끝없는 화젯거리지! 몇몇 쉽게 흥분하는 녀석들은 너희를 나와 비교하기까지 한다니까! 하하! 참 웃기는 녀석들! |
| 157 | `status/DefenseStanceChallenge/desc` | 유닛의 도전으로 라운드 동안 방어 자세 효과가 발동합니다. | 유닛은 라운드 동안 방어 자세의 효과를 발동시켜야 합니다. |
| 158 | `skill/PitH1_StormSpawner1/desc` | 각 라운드가 끝날 때 원소가 방출됩니다. | 각 라운드가 끝날 때 폭풍이 휘몰아칩니다. |
| 159 | `bonus/StolenItemsPriceBonus/desc` | 장물아비에게 할인해서 파는 | 장물아비에게 파는 |
| 160 | `item/PerchCabbage/desc` | 냄새는 오래가지만, 양배추 농어는 틸트렌에서 가장 인기 있는 요리로 손꼽힙니다. | 냄새는 오래가지만, 양배추 민물농어는 틸트렌에서 가장 인기 있는 요리로 손꼽힙니다. |
| 161 | `item/BraisedChicken/desc` | 가볍게 삶은 닭고기입니다. 기름이 뚝뚝 떨어집니다. | 가볍게 조린 닭고기입니다. 기름이 뚝뚝 떨어집니다. |
| 162 | `element/ConfessionThief/dialog/Choices/choices/line0/props.customTxt` | 조롱 | 조롱하기 |
| 163 | `element/ConfessionDrownedRival/dialog/Choices/choices/line0/props.customTxt` | 조롱 | 조롱하기 |
| 164 | `confessions/ConfessionThief/data/line2/choices/line0/tipText` | 조롱 | 조롱하기 |
| 165 | `confessions/ConfessionCurrentlyResearched/data/line2/choices/line1/tipText` | 조롱 | 조롱하기 |
| 166 | `confessions/ConfessionDrownedRival/data/line1/choices/line0/tipText` | 조롱 | 조롱하기 |
| 167 | `confessions/ConfessionDrownedRival/data/line2/choices/line0/tipText` | 자랑스러워하기 | 칭찬하기 |
| 168 | `confessions/ConfessionCleanceIsProud/data/line0/choices/line0/tipText` | 자랑스러워하기 | 칭찬하기 |
| 169 | `item/BackAccThiefLockpickDuration/desc` | 천하의 막돼먹은 강도들이라도 소중한 자물쇠 따개는 가장 세심하게 관리합니다. 그래서 녹이 슬지 않도록 공단에 싸서 보관하는 이들이 많습니다. | 천하의 막돼먹은 강도들이라도 소중한 자물쇠 따개는 가장 세심하게 관리합니다. 그래서 녹이 슬지 않도록 벨벳에 싸서 보관하는 이들이 많습니다. |
| 170 | `element/A1TrackersCampLerina/dialog/Next2/text` | 도끼를 받아 주십시오. 그 어떤 무기보다도 무리 괴물을 효과적으로 처치하도록 만든 것입니다. &lt;i&gt;학자들&lt;/i&gt;은 우리를 파괴하지 못했고, 오히려 강해지게 했습니다. | 도끼를 받아 주십시오. 그 어떤 무기보다도 괴물 무리를 효과적으로 처치하도록 만든 것입니다. &lt;i&gt;학자들&lt;/i&gt;은 우리를 파괴하지 못했고, 오히려 강해지게 했습니다. |
| 171 | `element/H1GhostPackAlazarEndLeader/dialog/SettingLog/text` | 윈프리스 교수가 유령 무리 괴물을 포획하도록 도왔습니다. | 윈프리스 교수가 유령 괴물 무리를 포획하도록 도왔습니다. |
| 172 | `element/Fief_Audience24/dialog/Start/choices/line2/props.tipText` | 우리 쪽 사람들을 유령 무리 괴물과 싸우러 보내지 않겠다고 거절합니다. | 우리 쪽 사람들을 유령 괴물 무리와 싸우러 보내지 않겠다고 거절합니다. |
| 173 | `item/Axe2HCommonTrackers/desc` | 세 가지 동물의 혼이 깃들어 있는 도끼입니다. 습지대 박새 깃털, 악어돼지 송곳니, 유령 무리 괴물의 모피가 들어갔습니다. | 세 가지 동물의 혼이 깃들어 있는 도끼입니다. 습지대 박새 깃털, 악어돼지 송곳니, 유령 괴물 무리의 모피가 들어갔습니다. |
| 174 | `item/ShieldUncoTrackers/desc` | 유령 무리 괴물의 발톱을 버텨내도록 만들어진 방패입니다. 이보다 더 튼튼한 방패는 찾기 어려울 겁니다. | 유령 괴물 무리의 발톱을 버텨내도록 만들어진 방패입니다. 이보다 더 튼튼한 방패는 찾기 어려울 겁니다. |
| 175 | `item/GhostPackChain/desc` | 유령 무리 괴물을 포획할 수 있는 사슬을 만드는 데 알라자르의 창의력이 모두 동원되었습니다. | 유령 괴물 무리를 포획할 수 있는 사슬을 만드는 데 알라자르의 창의력이 모두 동원되었습니다. |
| 176 | `status/BeastInfluence/desc` | ::value_stack_max::회 적용 후, 유닛이 유령 무리 괴물로 변신하여 적대적이 되고 부대를 떠납니다. | ::value_stack_max::회 적용 후, 유닛이 유령 괴물 무리로 변신하여 적대적이 되고 부대를 떠납니다. |
| 177 | `status/BeastInfluenceTransformed/desc` | 동물이 유령 무리 괴물로 변했습니다. 싸움이 끝나면 부대를 떠납니다.<br>&lt;b&gt;치유될 수 없습니다&lt;/b&gt; | 동물이 유령 괴물 무리로 변했습니다. 싸움이 끝나면 부대를 떠납니다.<br>&lt;b&gt;치유될 수 없습니다&lt;/b&gt; |
| 178 | `element/G2CompanionHeadquarterMaitredArme/dialog/Start/text` | 용병대 여러분! 성 엘레오르시여! 아주 오랫동안 소문은 많이 들었습니다! 여러분을 좀 가까이에서 봐도 될까요... 유명 인사를 실제로 만날 기회는 날마다 오는 게 아니니까요! | 용병대 너희구나! 성 엘레오르시여! 소문은 진작부터 많이 들었어! 너희 좀 가까이서 봐도 되겠어...? 진짜 유명 인사를 직접 만날 기회는 흔치 않으니까! |
| 179 | `element/G2CompanionHeadquarterMaitredArme/dialog/Sword2/text` | 다섯 왕국의 용병대를 결속시키는 연대의 이름에 따라, 그리고 어쩌면 여러분의 동료를 고용할 수 있다는 희망에서, 형제회에서는 제게 임무를 부여하여 여러분의 검술 실력을 한층 더 발전시킬 몇 가지 움직임을 가르치도록 했습니다. 어떻게 생각하십니까? | 다섯 왕국의 용병대를 하나로 묶는 연대의 이름으로, 그리고 어쩌면 너희 부대를 고용하고 싶다는 마음에서, 형제회가 나에게 임무를 맡겼어 — 너희의 검술을 한 단계 더 끌어올릴 몇 가지 움직임을 가르치라고. 어떻게 할래? |
| 180 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptSword1/text` | 아주 좋습니다!<br>이제 제 움직임을 하나하나 보고 그대로 따라 해 보십시오. 집중해서 잘 보십시오. 대부분 이걸 배우려는 학생은 상당한 비용을 낸답니다! | 훌륭해!<br>이제 내 움직임을 하나하나 보고 그대로 따라 해 봐. 집중해서 잘 봐둬 — 이걸 배우려는 학생들은 대부분 거금을 내니까! |
| 181 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptSword2/text` | 바로 그겁니다! 당신의 동료는 이제 가장 불가사의하고 비밀스러운 검의 신비를 깨우쳤습니다. 용병대 형제여, 당당하게 자부심을 가져도 좋습니다! | 이거면 됐어! 이제 너희의 동료는 검의 가장 불가사의하고 비밀스러운 신비를 깨우친 거야. 용병 형제여, 당당하게 자부심을 가져도 좋아! |
| 182 | `element/G2CompanionHeadquarterMaitredArme/dialog/Axe1/text` | 소문에 따르면 도끼를 당신만큼 대담하게 쓰는 이는 없다고 하더군. 나를 빼고 말이지. 마지막으로 솜씨를 발휘했던 건 고센베르크의 예술가 광장이었어! 하하! | 소문에 따르면 도끼를 너희만큼 대담하게 다루는 이는 없다더군. 물론 나만 빼고 — 고센베르크 예술가 광장에서 마지막으로 솜씨를 뽐냈을 때 말이야! 하하! |
| 183 | `element/G2CompanionHeadquarterMaitredArme/dialog/Axe2/text` | 어떻게 한번 나 정도 수준을 갖추는 데 도전해 보겠어? 다섯 왕국의 용병대를 결속시키는 연대의 이름에 따라, 그리고 거둘 수 있는 경제적 이익 때문에, 형제회에서는 내게 임무를 부여하여 가장 유명한 기술 몇 가지를 가르치도록 했어. | 이제 한번 나만큼의 경지에 도전해 볼래? 다섯 왕국의 용병대를 하나로 묶는 연대의 이름으로, 그리고 거둘 수 있는 이득을 위해서도, 형제회가 나에게 임무를 맡겼어 — 내 가장 유명한 기술 몇 가지를 가르치라고. |
| 184 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptAxe1/text` | 열정이 아주 마음에 들어! 아주 좋아. 그렇다면 긴장 풀고 편히 앉으라고. 무기 대가가 이 장엄한 무기를 어떻게 휘두르는지 제대로 보여줄 테니까! | 그 열정, 정말 마음에 들어! 좋아, 그럼 긴장 풀고 편히 앉아 있어. 무기 대가가 이 고귀한 무기를 어떻게 휘두르는지 제대로 보여줄 테니까! |
| 185 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptAxe2/text` | 굉장하지?<br>물론 너도 그래!<br>그리고 가장 놀라운 점은 네 동료도 이제 똑같이 할 수 있다는 사실이야! | 굉장하지?<br>물론 그렇겠지!<br>그리고 가장 놀라운 건, 이제 너희 부대도 똑같이 할 수 있다는 거야! |
| 186 | `element/G2CompanionHeadquarterMaitredArme/dialog/Mace2/text` | 그렇다 하더라도! 내가 아는 몇 가지 움직임을 더하면 그런 상상이 현실이 될 수 있다네. 형제회가 쏠쏠한 금액을 주면서 자네에게 그걸 가르쳐 주라고 부탁했네. 언젠가 자네가 형제회에 들어오리라고 기대하는 것 같더군. | 그런데 말이지! 그런 상상을 현실로 만들어 줄 움직임 몇 가지를 나는 알고 있어. 형제회가 — 그것도 두둑한 사례금을 주고 — 너희에게 그걸 가르쳐 달라고 부탁했지. 언젠가 너희가 형제회에 들어오길 바라는 모양이야! |
| 187 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptMace1/text` | 자네 동료에게 당연히 이 정도는 기대했지!<br>이제 잘 보라고. 곡예사들 말로는 내가 상대를 급습하는 모습이 먹잇감을 덮치는 독수리 같다더군. | 너희 부대라면 당연히 이 정도는 기대했지!<br>이제 잘 봐둬 — 곡예사들 말로는, 내가 상대를 덮치는 모습이 마치 먹잇감을 낚아채는 독수리 같다더군. |
| 188 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptMace2/text` | 전부 이해했나? 그렇다면, 공식적으로 자네가 둔기의 비밀을 모두 완전히 깨우쳤음을 공식적으로 선언할 수 있겠네! ...새로운 비밀이 나오기 전까지만! | 다 이해했지? 그렇다면, 이제 너희가 둔기의 비밀을 전부 깨우쳤다고 공식적으로 선언할 수 있겠어! ...새로운 비밀이 나오기 전까지만! |
| 189 | `element/G2CompanionHeadquarterMaitredArme/dialog/Polearm1/text` | 당신이 강도단을 꿰뚫어버리는 모습에 숭배자들이 엄청나게 많이 생겼답니다. 물론 저를 흠모하는 숭배자들엔 비할 바가 못 되지만요. 그래도 당신네 같은 소규모 집단치고는 꽤 인상적인 숫자예요! | 너희가 강도단을 꿰뚫어버리는 솜씨 덕에 숭배자가 꽤 많이 생겼더군. 물론 나를 따르는 숭배자들에 비할 바는 못 되지만... 그래도 너희 같은 작은 부대치고는 꽤 인상적이야! |
| 190 | `element/G2CompanionHeadquarterMaitredArme/dialog/Polearm2/text` | 여러분들이 그 악당들을 계속 추적해서 잡아주리라는 바람에서, 형제회에서는 저의 장창술을 전해주라고 부탁했어요. 어쩌면 여러분을 계속 고용할지도 모르니까요? 여러분이 조잡한 창을 들어도 죽음을 부르는 도구가 될 거예요! | 너희가 그 악당들을 계속 쫓아 잡아주길 바라는 마음에서, 그리고 어쩌면 너희를 계속 고용하려는 마음에서, 형제회가 나에게 장창술을 전해주라고 부탁했어. 너희 손에 들어가면, 하찮은 창 하나도 죽음을 부르는 도구가 될 테니까! |
| 191 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptPolearm1/text` | 현명한 결정이에요! 제 움직임을 잘 보세요. 바람처럼 순식간에 지나갈 테니까요. | 현명한 결정이야! 내 움직임을 잘 봐둬 — 바람처럼 순식간에 지나갈 테니까. |
| 192 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptPolearm2/text` | 제가 너무 빠르진 않았나요? 아니라고요?<br>참 다행스러운 얘기네요! 가장 가까이에 있는 미늘창을 집어 들고 다섯 왕국의 선량한 백성들에게 여러분이 얼마나 발전했는지 제대로 보여주세요. | 내가 너무 빨랐어? 아니라고?<br>그거 다행이네! 가까이에 있는 미늘창을 집어 들고, 다섯 왕국의 선량한 백성들에게 너희의 실력이 얼마나 늘었는지 제대로 보여줘. |
| 193 | `element/G2CompanionHeadquarterMaitredArme/dialog/Bow1/text` | 당신이 활로 목숨을 빼앗는 솜씨가 얼마나 뛰어난지 하라그의 추적자들까지 깊은 인상을 받았을 정도였지! 저 대단한 야만인들이 심지어 나와 비교하더라니까!<br>참 나, 웃기지도 않아서 원! | 너희가 활로 목숨을 빼앗는 솜씨에 하라그의 추적자들까지 감탄했을 정도야! 저 매력적인 야만인들이 너희를 나와 비교하기까지 했다니까!<br>참, 웃기는 녀석들이야. |
| 194 | `element/G2CompanionHeadquarterMaitredArme/dialog/Bow2/text` | 그렇지만, 어쩌면 내 가르침을 받아들일 준비가 되었을지도 모른다고 생각했지. 걱정할 것 없어. 내 수고비는 형제회에서 일부 지급할 테니까. 그러니까 머지않아 형제회에 저절로 빚이 생길 거야! | 그래도 이제 너희가 내 가르침을 받아들일 준비가 된 것 같아. 걱정 마, 내 수고비는 형제회가 일부 내줄 테니까 — 분명 머지않아 너희가 형제회에 빚을 지게 만들 셈이겠지! |
| 195 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptBow1/text` | 아주 잘 봐두라고. 난 화살을 딱 3발만 쏠 거니까! | 집중해서 잘 봐둬 — 화살은 딱 세 발만 쏠 테니까! |
| 196 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptBow2/text` | 꽤 유익했지? 이제 막 새로운 세상이 열린 거라고!<br>새로운 기술을 써 보고 싶어 근질근질한 게 눈에 보이는군! | 꽤 유익했지? 이제 너희에게 새로운 세상이 열린 거야!<br>새 기술을 써보고 싶어 근질근질한 게 얼굴에 다 보이는군! |
| 197 | `element/G2CompanionHeadquarterMaitredArme/dialog/Dagger1/text` | 남작한테 직접 당신에 관해 엄청난 얘기들을 들었다고. 내가 누구 말하는지는 알겠지! 그 어떤 강도라도 당신만큼 대상을 효과적으로 죽이지는 못한다더라고.<br>나야 당연히 그쪽 집단에서 오래전에 빠져나왔지! | 남작 본인한테 — 누구 말인지 알겠지! — 너희에 대해 대단한 얘기를 들었어. 어떤 강도도 너희만큼 효과적으로 상대를 죽이진 못한다더군.<br>물론 나는 그 무리에서 진작 빠져나왔지만! |
| 198 | `element/G2CompanionHeadquarterMaitredArme/dialog/Dagger2/text` | 그래서 고귀한 고센베르크 용병대가 내 도움을 받으러 온 것이기도 하지. 내가 아는 단검술을 모두 당신에게 가르치라는 임무를 맡겨주더군. 뭐, 모를 일이지. 당신과 관련하여 뭔가 큰 계획이 따로 있을지! | 그래서 고귀한 고센베르크 용병대가 나를 찾아온 것이기도 하지. 단검술에 관해 내가 아는 걸 전부 너희에게 가르치라는 임무를 받았어. 뭐, 모르는 일이지. 너희에게 뭔가 큰 계획이 있는 건지도! |
| 199 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptDagger1/text` | 당신의 열의는 정말 높이 사지만, 부탁이니 좀 얌전히 있으려고 해 봐. 내 재능은 아주 정교해서 내 움직임을 보려면 정신을 완전히 집중해야 해. | 그 열의는 정말 마음에 들어. 하지만 부탁이니 좀 얌전히 있어 봐. 내 재주가 워낙 정교해서, 내 움직임을 보려면 정신을 완전히 집중해야 하니까. |
| 200 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptDagger2/text` | 어때? 이런 건 처음 봤지?<br>가장 좋은 점은 이제 당신도 전부 다 할 수 있다는 거야! | 어때? 이런 건 처음 봤지?<br>그리고 가장 좋은 건, 이제 너희도 저걸 전부 할 수 있다는 거야! |
| 201 | `element/G2CompanionHeadquarterMaitredArme/dialog/Crossbow1/text` | 석궁은 최신 무기 중 하나입니다. 작동 방법을 이해하는 것 자체로도 대단한 일이죠! 완전히 통달하면 정말로 실력이 뛰어난 인물로 명성을 얻고도 남을 겁니다.<br>지금까지는, 그런 인물은 저밖에 없었죠... | 석궁은 우리 최신 무기 중 하나야. 작동 원리를 이해하는 것 자체로도 대단한 일이지! 실력으로 명성을 얻을 만큼 통달하는 건 정말 예외적인 일이고 말이야.<br>지금까지 그걸 해낸 사람은 나뿐이었어... |
| 202 | `element/G2CompanionHeadquarterMaitredArme/dialog/Crossbow2/text` | 그래서 다섯 왕국의 용병대를 결속시키는 연대의 이름에 따라, 형제회에서는 당신이 이 놀라운 발명품의 잠재력을 온전하게 쓸 수 있도록 가르쳐주라고 부탁했습니다. | 그래서 다섯 왕국의 용병대를 하나로 묶는 연대의 이름으로, 형제회가 나에게 부탁했어 — 이 놀라운 발명품의 잠재력을 너희가 온전히 쓸 수 있도록 가르쳐 달라고. |
| 203 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptCrossbow1/text` | 보고도 못 믿을 겁니다. 가능하리라고 생각도 못 해본 기술을 완벽하게 통달했으니까요! | 너희 눈을 못 믿게 될 거야. 가능하다고 생각조차 못 했을 기술을 나는 완벽하게 터득했으니까! |
| 204 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptCrossbow2/text` | 믿지 못하겠다는 그 표정이 정말 마음에 듭니다! 무기 대가는 언제나 사람들에게 그런 영향력을 발휘하죠. 특히 제가요! 하하! | 못 믿겠다는 너희 얼굴, 정말 마음에 들어! 무기 대가는 언제나 사람들에게 그런 반응을 끌어내지. 특히 나 같은 무기 대가는 말이야! 하하! |
| 205 | `element/G2CompanionHeadquarterMaitredArme/dialog/Fist1/text` | 벨레리온 해적에게서 직접 듣지 않았다면, 절대로 믿지 않았을 거야! 넌 카타르와 전투장갑을 쓰는 실력이 거의 나만큼 되어 보이는데.<br>솔직히, 모든 뛰어난 전사들 위에 나만 있다는 현실이 따분해지던 참이었거든... | 벨레리온 해적에게서 직접 듣지 않았다면, 절대 믿지 않았을 거야! 너희가 카타르와 전투장갑을 다루는 솜씨가 거의 나만큼 되는 것 같더군.<br>솔직히, 전사들의 정상에 나 혼자만 남아 있자니 좀 지겨워지던 참이었거든... |
| 206 | `element/G2CompanionHeadquarterMaitredArme/dialog/Fist2/text` | 그래서 형제회의 임무를 수락하니 굉장히 마음이 편해지더라고. 그건 바로 너를 가르쳐서 궁극적으로는 이 몸, 바로 무기 대가와 겨룰 만한 실력을 갖추게 하는 것이지! | 그래서 형제회의 임무를 받아든 게 정말 다행이었어 — 너희에게, 이 몸 무기 대가와 마침내 겨룰 수 있는 실력을 갖추게 해줄 지식을 전해주는 임무 말이야! |
| 207 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptFist1/text` | 역시 그럴 줄 알았어!<br>이제 뒤로 물러나서 잘 봐두라고... | 역시 그럴 줄 알았어!<br>이제 뒤로 물러서서 잘 봐둬... |
| 208 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptFist2/text` | 어때? 카타르를 그런 식으로 쓰는 걸 상상이나 해봤어? 뭐, 이젠 알겠지! | 어때? 카타르를 저런 식으로 쓸 수 있다고 상상이나 해봤어? 뭐, 이제 알겠지! |
| 209 | `element/G2CompanionHeadquarterMaitredArme/dialog/Censer1/text` | 학자인 친구들이 많이 있는데, 전부 수수께끼의 용병대를 찬양하는 찬가를 불렀지. 그 용병대는 소피 아드르 알라자르에 버금가는 실력을 갖추고 향로를 휘두른다고 하더군.<br>아, 학자들이란! 참 과장을 잘하는 것 같지 않은가? | 학자인 친구들이 꽤 있는데, 그 녀석들이 하나같이 어떤 수수께끼의 용병대를 칭송했어 — 소피 아드르 알라자르에 버금가는 솜씨로 향로를 휘두른다면서.<br>아, 학자들이란! 참 과장이 심한 녀석들이라니까. |
| 210 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptCenser1/text` | 용병대, 각오 단단히 해라. 너희가 향로에 관해 안다고 생각하는 게 전부 다 완전히 뒤집힐 테니! | 용병대, 각오 단단히 해. 너희가 향로에 대해 안다고 생각하는 게 전부 다 뒤집힐 테니까! |
| 211 | `element/G2CompanionHeadquarterMaitredArme/dialog/AcceptCenser2/text` | 잠깐 숨을 고를 시간을 주지. 그렇게 많은 지식이 한꺼번에 들어가면 알라자르 대학 학장이라도 두통이 생길 테니까! | 잠깐 숨 고를 시간을 주지. 그렇게 많은 지식이 한꺼번에 들어가면 알라자르 대학 학장이라도 두통이 날 테니까! |
| 212 | `element/G2CompanionHeadquarterMaitredArme/dialog/Wait/text` | 새로운 기술을 가르쳐주면 정말 좋겠지만, 넌 아직 준비가 안 됐는걸. | 새로운 기술을 가르쳐주면 정말 좋겠지만, 너희는 아직 준비가 안 됐어. |
| 213 | `element/FishingRodOutsideFreshwater/dialog/ActionName/text` | 물고기 | 낚시 |
| 214 | `element/FishingRodDeepSea/dialog/ActionName/text` | 물고기 | 낚시 |
| 215 | `element/FishingRodFreshwater/dialog/ActionName/text` | 물고기 | 낚시 |
| 216 | `element/G1RuinsFishingRod/dialog/ActionName/text` | 물고기 | 낚시 |
| 217 | `item/MaceRarePit1/desc` | 믿을 수 없는 수준의 무게지만 그에 맞먹을 만큼 믿을 수 없는 효율을 자랑합니다. | 이 둔기는 믿을 수 없는 수준의 무게지만, 그에 맞먹을 만큼 믿을 수 없는 효율을 자랑합니다. |
| 218 | `item/PitFoeWeaponMace/desc` | 믿을 수 없는 수준의 무게지만 그에 맞먹을 만큼 믿을 수 없는 효율을 자랑합니다. | 이 둔기는 믿을 수 없는 수준의 무게지만, 그에 맞먹을 만큼 믿을 수 없는 효율을 자랑합니다. |
| 219 | `confessions/ConfessionArenaWin/data/line2/choices/line1/texts/line1/text` | [FX]모두에게 안심하라고 합니다 | [FX]모두에게 안심을 구합니다 |
| 220 | `element/ConfessionHate/dialog/StartAggressive_FN/text` | ::name::을(를) 완전히 때려눕혀 버려야겠습니다. | ::name::을(를) 완전히 때려눕혀 버려야겠어요. |
| 221 | `element/ConfessionNoAnimal/dialog/Choices/choices/line1/props.tipText` | [XX]결정에 의문을 품습니다 | [XX]대장의 리더십에 의문을 품습니다 |
| 222 | `item/BowRarePit/desc` | 꽤 진짜처럼 보이게 은색으로 칠해진 문장 한두 개가 달려 있는 데 비해, 정작 만들어진 나무는 평범한 활입니다. | 은색 페인트를 한두 겹 칠해 꽤 진짜처럼 보이지만, 정작 이 활은 평범한 나무로 만들어졌습니다. |
| 223 | `element/ConfessionArenaWin/dialog/StartCompassionate_XX/choices/line1/props.tipText` | [MX]모두 안심하라고 요청합니다 | [MX]모두에게 안심을 구합니다 |
| 224 | `element/ConfessionArenaWin/dialog/StartCompassionate_XX/choices/line2/props.tipText` | [FX]모두 안심하라고 요청합니다 | [FX]모두에게 안심을 구합니다 |
| 225 | `element/ConfessionSkelmarPrisoner/dialog/StartAggressive_XX/text` | 저 괴물은 밧줄로 묶어 놔야 합니다. | 저 괴물은 교수형에 처해져야 합니다 |
| 226 | `status/Burning/desc` | 최대 [Health]의 ::percent_value::를 잃습니다. 턴이 끝날 때, 인접한 유닛에게 불이 번집니다.<br>유닛이 기술로 이동하지 않으면 제거됩니다. | 최대 [Health]의 ::percent_value::를 잃습니다. 턴이 끝날 때, 인접한 유닛에게 불이 번집니다.<br>유닛이 기술로 이동하면 제거됩니다. |
| 227 | `skill/Trickery/desc` | 대상에게 [DMG]를 줍니다. 비전투 상태의 아군이 다른 아군 옆에 있으면, 해당 아군은 강제로 대상을 교전하게 하고 [Fervor] 효과를 ::value1:: 얻습니다. | 대상에게 [DMG]를 줍니다. 비전투 상태의 아군이 대상에 인접해 있으면, 해당 아군은 대상을 강제로 교전시키고 [Fervor] 효과를 ::value1:: 얻습니다. |
| 228 | `unitClass/Thaumaturge` | 마술사 | 비술사 |
| 229 | `attribute/Health` | 체력 | 생명력 |
| 230 | `attribute/MaxHealth` | 체력 | 최대 생명력 |
| 231 | `attribute/Constitution` | 기질 | 건강 |
| 232 | `notify/NotifyTraitUnlock` | 특성을 해제 | 특성을 획득 |
| 233 | `notify/NotifyRecruit` | 동료 발견 / 부대에 들어왔습니다 | 동료 복귀 / 부대에 복귀했습니다 |
| 234 | `item/LightHelmetLegendaryDihya` | 디흐야 대부분이 | 디흐야의 왕 |
| 235 | `element/HuntBonus_PrintsFriendly` | 야생 동물이 아닌 것 같습니다 | 일반적인 야생 동물은 아닌 것 같습니다 |
| 236 | `element/E1CavePathRoom5IronActivity` | 집어 들기 | 채굴하기 |
| 237 | `element/HaragPatrolGuardLeader` | …힘을 보태줘서 고맙다 | …협조해줘서 고맙다 |
| 238 | `skill/JusticeHand` | 대상이 능력으로 | 대상이 이 기술로 |
| 239 | `skill/KnockOut` | 의식 상실 | 포획 |
| 240 | `skill/PrisonerFree` | 도망치세요! | 해방 |
| 241 | `skill/ArterialPrecision` | 정밀한 동맥 | 동맥 찌르기 |
| 242 | `status/OnYourGuard` | 경계 태세 | 반격 태세 |
| 243 | `status/Bloodthirsty` | 항응고 무기 | 출혈 유발 |
| 244 | `status/Poisoner` | 독성 무기 | 독 발린 무기 |
| 245 | `status/Replay` | 두 번째 기회 | 행동폭증 |
| 246 | `status/Savagery` | 야만성 | 응징 |
| 247 | `status/Tired` | 피로함 | 피로 |
| 248 | `status/Watchful` | 언제나 경계 | 경계 태세 |
| 249 | `trait/AlazarLover` | 애호가 | 태생 |
| 250 | `trait/EdoranLover` | 애호가 | 태생 |
| 251 | `trait/GosenbergLover` | 애호가 | 태생 |
| 252 | `trait/HaragLover` | 애호가 | 태생 |
| 253 | `icon/DlgFinish` | 완수 | 처형 |
| 254 | `icon/UnitFleeBattle` | 도망치세요! | 도망 |
| 255 | `mission/RatInvasion` | 몰살 | 해충 구제: |
| 256 | `mission/Ruin` | 위치 찾기 | 탐사: |
| 257 | `mission/TrackDown` | 포획하기 | 납치: |
| 258 | `mission/DesignedMission` | 요청한 도움 | 의뢰: |
| 259 | `mission/Harvest` | 수집 | 수거: |
| 260 | `mission/Assassinate` | 암살 | 암살: |
| 261 | `mission/Bounty` | 완전한 제거 | 섬멸: |
| 262 | `mission/BountyAlazar` | 완전한 제거 | 섬멸: |
| 263 | `mission/BountyGosenberg` | 완전한 제거 | 섬멸: |
| 264 | `mission/BountyHarag` | 완전한 제거 | 섬멸: |
| 265 | `mission/BountySkelmar` | 완전한 제거 | 섬멸: |
| 266 | `mission/WeeklyBounty` | 완전한 제거 | 섬멸: |
| 267 | `fiefMission/MissionAudience_44` | 완전한 제거 | 섬멸: |

### 6. Untranslated text & clarifications — 8

One untranslated description exposed in English, six descriptions whose meaning was inverted by translation-memory contamination, and one smoothed to match actual behaviour.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `item/BeltAccPushDistance` | (영어 원문 그대로 노출)<br>Reinforced with wood and metal, this padded belt is easy to put on and relieves the wearer: back pain. | 나무와 금속으로 보강된 이 푹신한 허리띠는 착용하기 간편하며, 착용자의 허리 통증을 덜어줍니다. |
| 2 | `bonus/MisanthropicTroop` | 관계 화면에서, 적 2명은 ::actionName:: 행동을 하여 ::value::의 영향력으로 반사회적 인격장애자 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다. | 관계 화면에서, 적 2명은 ::actionName:: 행동을 하여 ::value::의 영향력으로 반사회적 인격장애자 특성을 얻을 수 있습니다. |
| 3 | `bonus/FirecampUpgrade2_Influence` | 행복도가 최대일 때, 추가되는 행복도 1포인트마다 영향력을 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다. | 행복도가 최대일 때, 추가되는 행복도 1포인트마다 영향력을 ::value::씩 획득합니다. |
| 4 | `bonus/InfluenceGainAssassinationMission` | 암살 임무를 완료하면 영향력도 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다. | 암살 임무를 완료하면 영향력도 ::value:: 생성됩니다. |
| 5 | `bonus/InfluenceGainTradeGoods` | 교역품을 정가보다 더 높은 가격으로 팔면 영향력도 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다. | 교역품을 정가보다 더 높은 가격으로 팔면 영향력도 ::value:: 생성됩니다. |
| 6 | `bonus/InfluenceGainPrisonnersGiven` | 포로를 넘기면 영향력도 ::value:: 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다. | 포로를 넘기면 영향력도 ::value:: 생성됩니다. |
| 7 | `bonus/InfluenceGainRatNest` | 쥐 소굴을 소탕하면 영향력도 ::value:: 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다. | 쥐 소굴을 소탕하면 영향력도 ::value:: 생성됩니다. |
| 8 | `skill/S_Captured_7_2` | 기회 공격 시 [Corrosion]을 ::value1:: 적용합니다. 갑옷이 없는 유닛에게는 대신 [Bleeding]을 적용합니다. | 기회 공격 시, 갑옷이 있는 대상에게 [Corrosion]을 ::value1:: 부여하고,<br>갑옷이 없는 대상에게는 대신 [Bleeding]을 부여합니다. |

### 7. UI strings (texts_ko) — 26

Menus, tooltips and notifications.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `texts/gain_speciality` | 특선 요리 &lt;trait&gt;::trait::&lt;/trait&gt;을(를) 해제했습니다 | 특기 &lt;trait&gt;::trait::&lt;/trait&gt;을(를) 획득했습니다 |
| 2 | `texts/action_explored` | 빌리기 | 돌아가기 |
| 3 | `texts/dialog_cost` | ::cost::개를 | ::cost:: 을(를) |
| 4 | `texts/strategy_desc` | 내용을 잃고 | 내용을 읽고 |
| 5 | `texts/dialog_requires` | ::cost::을(를) 들어야 | ::cost:: 필요 |
| 6 | `texts/add_companion` | 부대에 추가 | 부대에 복귀시키기 (group: counter_garnison) |
| 7 | `texts/defended_place` | 방어한 위치 | 탈환할 위치 |
| 8 | `texts/gather_def_action` | 집어 들기 | 채집하기 |
| 9 | `texts/leave_companion` | 동료 버리기 | 동료 대기시키기 (group: counter_garnison) |
| 10 | `texts/ambush_roaming` | 매복이다! | 기습! |
| 11 | `texts/attack_surprise_roaming` | 매복이다! | 기습! |
| 12 | `texts/gain_companion` | 동료와 ::value:: 관계입니다. | 동료와 관계 ::value:: |
| 13 | `texts/gain_speciality` | &lt;b&gt;::name::&lt;/b&gt; 이(가) 특선 요리 &lt;trait&gt;::trait::&lt;/trait&gt;을(를) 해제했습니다. | &lt;b&gt;::name::&lt;/b&gt; 이(가) 특기 &lt;trait&gt;::trait::&lt;/trait&gt;을(를) 획득했습니다. |
| 14 | `texts/voustesprtsaffronterlenferlamortestimmdiatelaretraiteestpluspunitivetoutcompagnonfuyardestperdulesgroupesennemissontplusrapideslesdsengagementssontpluspunitifsladifficultgnraleestsonmaximum` | 퇴각 시 더 큰 불이익을 받습니다. | 전투 이탈 시 더 큰 불이익을 받습니다. |
| 15 | `texts/willpower_resolve_bonus` | (상대 하나당 1회) | (교전 하나당 1회) |
| 16 | `texts/nameestcapablededterminerquelegroupedanimauxestpartiverslesudouest` | ::name::은(는) 동물들이 남동쪽으로 갔다는 것을 알아냈습니다. | ::name::은(는) 동물들이 남서쪽으로 갔다는 것을 알아냈습니다. |
| 17 | `texts/unlockedProd` | 생산 잠김: | 생산 해금: |
| 18 | `texts/percent_col_name` | 애호가 | 호감도 |
| 19 | `texts/dialog_goal_desc` | 해결: | 목표: |
| 20 | `texts/skill_temporary` | 다음 휴식까지 지속 보너스 | 다음 휴식까지 지속되는 패시브 보너스 |
| 21 | `texts/desc#3` | 협상 미터기를 조정하면 더 좋은 가격으로 계약하고 영향력을 얻을 수 있습니다. | 협상 미터기를 조정하면 영향력을 대가로 더 좋은 가격으로 계약할 수 있습니다. |
| 22 | `texts/food_production` | ::name::이(가) 교대 근무마다 각 요리를 최대 ::value::개 만들 수 있습니다. 모든 요리는 순서대로 만들어집니다. 그러므로 생산은 판매 확률에 따라 달라집니다. | ::name::이(가) 교대 근무마다 각 요리를 최대 ::value::개 만들 수 있습니다. 모든 요리는 주문에 따라 만들어집니다. 그러므로 생산은 판매 확률에 따라 달라집니다. |
| 23 | `texts/tip_aging` | 술통 숙성 중<br><br> 눈금이 가득 찰 때마다, 술통 안 술의 숙성도&lt;img src="icon/QualityStar"/&gt;가 1씩 올라가므로, 술의 가치가 상승합니다.<br><br> 숙성된 술통에서도 술을 생산할 수 있지만, 술 유형에 따라 &lt;img src="icon/QualityStar"/&gt;마다 생산성이 하락합니다.<br><br> 비주류 음료는 &lt;img src="icon/QualityStar"/&gt; 2개를 넘을 수 없습니다. | 술통 숙성 중<br><br> 눈금이 가득 찰 때마다, 술통 안 술의 숙성도&lt;img src="icon/QualityStar"/&gt;가 1씩 올라가므로, 술의 가치가 상승합니다.<br><br> 숙성된 술통에서도 술을 생산할 수 있지만, 술 유형에 따라 &lt;img src="icon/QualityStar"/&gt;마다 생산성이 하락합니다.<br><br> 주류 음료는 &lt;img src="icon/QualityStar"/&gt; 2개를 넘을 수 없습니다. |
| 24 | `texts/tip_missing_raw_materials` | 마을 제련소로 가면 살 수 있습니다. | 마을 대장간으로 가면 살 수 있습니다. |
| 25 | `texts/grimoire_need_city_forge` | 마을 제련소에서 이용할 수 있습니다. | 마을 대장간에서 이용할 수 있습니다. |
| 26 | `texts/recipe_forge_desc` | 제련하는 법을 배웁니다: ::name:: | 단조하는 법을 배웁니다: ::name:: |

### 8. Spacing fixes — 8

Fixed missing spaces where a name token (`::name::`), markup (`[..]`) or punctuation was glued to the preceding word.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `confessions/ConfessionHate (line3/…/line0)` | [XX]천천히::name::와(과) 잘 풀어봅니다 | [XX]천천히 ::name::와(과) 잘 풀어봅니다 |
| 2 | `confessions/ConfessionLycanRecruit (line1/…/line0)` | [XX]위협::name:: | [XX]위협 ::name:: |
| 3 | `skill/Slashes (desc)` | [DMG]를::value1::회 줍니다 | [DMG]를 ::value1::회 줍니다 |
| 4 | `skill/Mace2HBeast (desc)` | 모두에게[TheBeastMark]을 적용합니다 | 모두에게 [TheBeastMark]을 적용합니다 |
| 5 | `element/Bourgomaster (dialog/Next)` | 하니까요!에도란은 | 하니까요! 에도란은 |
| 6 | `element/Recruit_Harag (dialog/Generic2)` | 일입니다!저에겐 | 일입니다! 저에겐 |
| 7 | `element/ConfessionInLove (dialog/StartAggressive_FF)` | 말할 거예요.그 사람을 | 말할 거예요. 그 사람을 |
| 8 | `startChoice/TroopBandits (introText)` | 사람,그리고 | 사람, 그리고 |

### 9. Codex (lore documents) re-translation — 28

The Codex entries narrated by the chronicler 'Erius' were re-translated against several source languages. First person ('I') and character spellings were unified across the series.

| # | Location | Before | After |
|---:|---|---|---|
| 1 | `item/FightersCodex1/desc` | 친애하는 독자 여러분, | 친애하는 독자여, |
| 2 | `item/FightersCodex2/desc` | 이 몸은 지식의 탐구를 | 나는 지식의 탐구를 |
| 3 | `item/FightersCodex2/desc` | 나직한 언덕과 포도원들 사이에 똑바르게 세워진 건물은 | 완만한 구릉과 포도원 한가운데 반듯하게 자리한 건물은 |
| 4 | `item/ArtistCodex3/desc` | 호수 건너편, 아메사 마을 반대편에서 불꽃놀이를 선보이곤 하던 예술가는 오늘날까지도 바위투성이 집단 거주지에 산다. | 그 예술가는 호수 건너편, 오늘날까지 바위로 둘러싸인 작은 마을로 남아 있는 아메사 마을 맞은편에서 불꽃놀이를 터뜨리곤 했다. |
| 5 | `item/ExploratorCodex2/desc` | 라하르트의 마을에서 유물로 보호하는 나침반은 | 라하르타 마을이 유물처럼 지키는 나침반은 |
| 6 | `item/ExploratorCodex3/desc` | 강섬 북쪽에 있는 피난처로 | 강섬 북쪽에 있는 성소로 |
| 7 | `item/GeneralCodex1/desc` | 그런 일이 일어날 리가 없다. | 그러나 그 일은 실현되지 않았다. |
| 8 | `item/GeneralCodex2/desc` | 우리가 아이처럼 아끼던 길과 들판은 | 우리가 어린 시절 아꼈던 길과 들판은 |
| 9 | `item/GeneralCodex3/desc` | 부디 그 여자가 티사 항구의 난파선 안에서 파멸의 악취에 둘러싸인 채 산 것과는 거리가 멀게 썩어가기를. | 부디 그녀의 육신이 산 자들로부터 멀리, 티사 항구의 잔해 속에서, 파멸의 악취에 둘러싸인 채 썩어가기를. |
| 10 | `item/MerchantCodex1/desc` | 선지자였다는 | 선견지명이 있는 인물이었다는 |
| 11 | `item/MerchantCodex2/desc` | 이 항구는 다른 어느 곳과도 별다를 것 없는 평범한 반도를 번영하는 지역으로 바꾼 곳이니, 만든 사람은 더 나은 후대를 누릴 자격이 있었다. | 이 항구는 다른 어느 곳과도 견줄 수 없이 독특하며, 평범한 반도를 번영하는 지역으로 바꾼 곳이니, 만든 사람은 후대의 더 나은 평가를 받을 자격이 있었다. |
| 12 | `item/MerchantCodex3/desc` | 상인 왕이 후계자를 인정하지 않은 건 자신의 고생을 그렇게 대놓고 고마워하지 않는 행태가 원인이었을 것이다. | 이렇게 대놓고 은혜를 모르는 태도는 상인 왕이 후계자들에게 물려주지 않은 것에서 비롯되었을지도 모른다. |
| 13 | `item/AdmiralCodex2/desc` | 난 바다의 왕자이자 | 나는 바다의 왕자이자 |
| 14 | `item/CitizenCodex1/desc` | 요즘엔 거의 아무도 찾아오지 않는다 하더라도, | 요즘엔 거의 아무도 찾지 않는데, |
| 15 | `item/MakerCodex1/desc` | 베르게르나를 직접 저지했다. | 스스로 베르게르나로 향했다. |
| 16 | `item/MakerCodex1/desc` | 지프리드의 군대 | 지프리트의 군대 |
| 17 | `item/MakerCodex2/desc` | 적이 자신들의 작품을 발견하고 | 적이 자신들의 작품을 손에 넣어 |
| 18 | `item/MakerCodex3/desc` | 우라슈의 지하실이 파괴되었다고 | 우라슈의 지하 묘소가 파괴되었다고 |
| 19 | `item/MakerCodex3/desc` | 어떻게 죽을 때 우리가 직접 창조한 흉물을 함께 처리한다는 확신을 할 수 있을까? | 어떻게 죽음과 함께 우리가 직접 창조한 흉물들을 무덤으로 데려갈 수 있다고 확신할 수 있을까? |
| 20 | `item/HermitCodex1/desc` | 평생 스스로 동시대 사람들에게서 고립되었는데도, 결국 도시의 소란한 대중들의 손에 죽고 나서야 명예를 얻다니! | 평생 동시대 사람들에게서 스스로를 고립시키며 살았건만, 결국 죽어서야 도시의 북적이는 군중들에게서 명예를 얻다니! |
| 21 | `item/HermitCodex1/desc` | 벨릿을 기억하며 | 벨리트를 기억하며 |
| 22 | `item/HermitCodex2/desc` | 학자의 자격을 갖추었다고 주장하는 행위는 | 학자의 공로를 자기 것으로 삼는 행위는 |
| 23 | `item/HermitCodex2/desc` | 정치적 흥미로 용서될 일이 아니다 | 정치적 이해관계로 용서될 일이 아니다 |
| 24 | `item/PathKnowledgePage1/desc` | 난 그 물건을 | 나는 그 물건을 |
| 25 | `item/PathKnowledgePage4/desc` | 그것을 내가 만든 발명품과 함께 두었다. | 이 발명품이 나의 출발점이었다. |
| 26 | `item/CitizenCodex1 (name)` | 시민의 고문서 - 제 I 장 | 시민의 고문서 - 제I장 |
| 27 | `item/CitizenCodex2 (name)` | 시민의 고문서 - 제 II 장 | 시민의 고문서 - 제II장 |
| 28 | `item/CitizenCodex3 (name)` | 시민의 고문서 - 제 III 장 | 시민의 고문서 - 제III장 |

### 10. Additional fixes in v3.5.1

Sections 1–9 above are as of v3.5.0. v3.5.1 was rolled out in seven batches, bringing `export_ko.xml` from **933 to 970 nodes**, `texts_ko.xml` from **29 to 32 nodes**, and adding **10 skills** in `data.cdb`.

#### 10-1. Werewolf rest warning — texts, 3 items

The rest warning for a lycanthropy unit said the `[Werewolf]` trait would be **"removed"** — a meaning inversion. The source `unlock` means **acquired/activated**.

| Location | Before | After |
|---|---|---|
| `ui/rest/confirm_werewolf` | `[Werewolf] 특성이 해제됩니다` | `[Werewolf] 특성을 획득하게 됩니다` |
| `ui/rest/confirm_werewolf_woman` | `[Werewolf] 특성이 해제됩니다` | `[Werewolf] 특성을 획득하게 됩니다` |
| `ui/rest/confirm_werewolves` | `[Werewolf] 특성이 해제됩니다` | `[Werewolf] 특성을 획득하게 됩니다` |

#### 10-2. Burning mastery description — export, 1 item

A double mistranslation: `taste` rendered as "sensation" and `seared` (passive) as "searing" (active). Nine source languages converge on "developing a strong taste for seared flesh".

| Location | Before | After |
|---|---|---|
| `item/BurningMastery/desc` | 부대가 살덩이를 그슬리는 감각을 키우고 있습니다. | 부대가 그을린 살점 맛을 들여가고 있습니다. |

#### 10-3. 30 new mistranslations — export

Confirmed against the French (FR) and English (EN) source texts.

| Location | Before | After |
|---|---|---|
| `icon/TavernCommandAction/text` | 주문 | 주문하기 |
| `icon/Expulse/text` | 차기 | 쫓아내기 |
| `element/A2HutWitchCat1/dialog/ActionName/text` | 반려동물 | 쓰다듬기 |
| `element/T9Cemetery/dialog/ActionName/text` | 반려동물 | 쓰다듬기 |
| `element/E2R6TowerSmilodon/dialog/ActionName/text` | 어루만지기 | 쓰다듬기 |
| `element/E2R6TowerSmilodon/dialog/Start/choices/line0/props.customTxt` | 어루만질까요? | 쓰다듬을까요? |
| `icon/DigAction/text` | 파기 | 땅 파기 |
| `element/A1Treasure/dialog/ActionName/text` | 파기 | 땅 파기 |
| `element/A2Treasure/dialog/ActionName/text` | 파기 | 땅 파기 |
| `element/B1Treasure/dialog/ActionName/text` | 파기 | 땅 파기 |
| `element/E1Treasure/dialog/ActionName/text` | 파기 | 땅 파기 |
| `element/E2Treasure/dialog/ActionName/text` | 파기 | 땅 파기 |
| `element/E3Treasure/dialog/ActionName/text` | 파기 | 땅 파기 |
| `element/E3TreasureInquisition/dialog/ActionName/text` | 파기 | 땅 파기 |
| `element/G2AmbassyCaveEntrance/dialog/ActionName/text` | 파기 | 땅 파기 |
| `element/H1Treasure/dialog/ActionName/text` | 파기 | 땅 파기 |
| `element/IR2Treasure/dialog/ActionName/text` | 파기 | 땅 파기 |
| `itemType/Rig/name` | 항해 | 돛 |
| `itemType/SquareSail/name` | 항해 | 돛 |
| `itemType/TriangularSail/name` | 항해 (trailing space) | 돛 (trailing space kept) |
| `itemType/LugSail/name` | 항해 | 돛 |
| `unitClass/Pit321/name` | 울타리 | 장물아비 |
| `trait/Pet/name` | 어루만지기 | 반려동물 |
| `element/ConfessionOnBoard/dialog/Choices/choices/line0/props.customTxt` | 어루만지기 | 쓰다듬기 |
| `element/ConfessionOnBoard/dialog/Choices/choices/line0/props.tipText` | [XX]동물을 어루만집니다. | [XX]동물을 쓰다듬습니다. |
| `confessions/ConfessionOnBoard/data/line1/choices/line0/tipText` | 어루만지기 | 쓰다듬기 |
| `confessions/ConfessionOnBoard/data/line1/choices/line0/texts/line0/text` | [XX]동물을 어루만집니다. | [XX]동물을 쓰다듬습니다. |
| `confessions/ConfessionLycanRecruit/data/line4/choices/line0/tipText` | 어루만지기 | 쓰다듬기 |
| `itemType/Command/name` | 주문 | 지휘 |
| `unitClass/Sailor/name` | 기회주의자 | 돛 조정수 |

#### 10-4. "Enhanced Visibility" insignia description — export, 1 item

Confirmed against the in-game script (`LightHelmetGuard`). The original inverted active/passive and overstated "every time" (it only triggers when an enemy engages this unit, and once while the engagement holds).

| Location | Before | After |
|---|---|---|
| `skill/LightHelmetGuard/desc` | 유닛이 적과 교전할 때마다, 기회 공격을 실행합니다. | 적이 이 유닛에게 교전을 걸면 그 적에게 기회 공격을 가합니다. 자신이 교전을 걸 때는 발동하지 않으며, 교전이 유지되는 동안에는 1회만 발동합니다. |

#### 10-5. Status name normalization + status tooltips — export 5 · data.cdb 10

① The status `Galvanization` ("고무됨", participle) was normalized to the noun form used by other statuses, and the unregistered `Motivation` was added. Renaming a display name cascades into the particle (final consonant) of sentences that reference the token (5 nodes total).
② 10 skills whose description mentions a status but whose bottom tooltip box never appeared now have `props.tooltipStatus` in `data.cdb`. This field exists only in `data.cdb`, not in the language files, hence the `cdbPatch`.

| Location | Before | After |
|---|---|---|
| `status/Galvanization/name` | 고무됨 | 고무 |
| `status/Motivation/name` | 동기 부여됨 | 동기 부여 |
| (4 particle-cascade rows) | …고무됨이 / 을 / 은… | …고무가 / 를 / 는… |

Added to the `data.cdb` `skill` sheet `props.tooltipStatus`: `HeavyHelmetSkelmar`→`Destabilization` · `SwiftJustice`→`Destabilization` · `ArenaMecanism`→`Aim` · `BrutalEngagement`→`Fragility` · `OilMomentumStrike`→`Fury` · `CU7Sword2H`→`GuardBonusStatus` · `HungryBite`→`BloodCharge` · `FoodBonus_OppStack`→`Preparation` · `MediumHelmetLegendaryGeneral`→`Ready` · `LightHelmetSkelmar`→`Galvanization`

#### 10-6. "Charcoal-black Scarf" Tules particle — export, 1 item

In the game's lore, Tules is not a place but a **deity/spirit** family (little gods · Tule Queen), so the dative "에게서" (from a person) is correct, not the locative "에서". Seven localizations agree.

| Location | Before | After |
|---|---|---|
| `item/BeltAccPit4/desc` | …막실루스가 툴레**에서** 훔쳐… | …막실루스가 툴레**에게서** 훔쳐… |

#### 10-7. "장학생" → "대학생" naming fix — export, 6 items

The tavern regulars group `groupType/Scholars` was labeled "장학생" (scholarship student), which does not match its actual meaning (students / university students). The display name is corrected to **대학생 (university student)**, and the 5 tavern lines that referred to the group were unified accordingly. Only the one case where "대" would double up ("대학교 장학생") was rendered as **"대학교 학생"**.

| Location | Before | After |
|---|---|---|
| `groupType/Scholars/name` | 장학생 | 대학생 |
| `element/Tavern_Choice_10/dialog/Start/choices/line0/props.tipText` | 대학교 장학생들이 … | 대학교 학생들이 … |
| `element/Tavern_Choice_10/dialog/Start/choices/line0/gains.customDesc/line0/text` | …장학생을 받지 않습니다. | …대학생을 받지 않습니다. |
| `element/Tavern_Choice_10/dialog/Start/choices/line1/gains.customDesc/line0/text` | …장학생들이 … | …대학생들이 … |
| `element/Tavern_Choice_48/dialog/Next1/choices/line0/props.tipText` | …장학생들의 선물을 받습니다. | …대학생들의 선물을 받습니다. |
| `element/Tavern_Event_3/dialog/TavernEvent/text` | 장학생이 메뉴에 적힌 오타를 고쳐주었습니다. | 대학생들이 메뉴에 적힌 오타를 고쳐주었습니다. |

> The group name was briefly changed to "학자" in v3.5.0, but that collides with the in-game **profession "학자"** (`Scholar`), so "대학생" is the final choice. The profession "학자" is left untouched.

### 11. Additional fixes in v3.6.0

Sections 1–10 above cover everything up to v3.5.1. v3.6.0 addresses the **mistranslations and behavior mismatches** in the **Knights of Fardensa DLC skills** and non-DLC skills, plus missing conditions and wording in the Horseman skill-tree goals, and further **unifies the Horseman goal wording** and **corrects the "Merciless Herald" description**, applying **100 rows**; as a result `export_ko.xml` went from **970 to 1041 nodes** (`texts_ko.xml` **32 to 34**; `data.cdb` 10 is unchanged).

#### 11-1. DLC skill mistranslations & literal phrasing — export, 19 items

Mistranslations and literal phrasing confirmed by comparing the FR/EN originals with the in-game code.

| Location | Before | After |
|---|---|---|
| `skill/HeavyHelmetNobleGuard/desc` | 이 유닛이 교전하지 않은 유닛에게서 [DamageReducePercent]를 ::percent_value1:: 적게 받습니다. 이 유닛이 교전하지 않은 유닛에게서 [DamageBonusPercent]를 ::percent_value2:: 더 받습니다. | 이 유닛은 교전 중이 아닌 상대에게서 [DamageReducePercent]가 ::percent_value1:: 감소합니다. 이 유닛과 교전 중인 상대에게서는 [DamageBonusPercent]가 ::percent_value2:: 증가합니다. |
| `skill/Champion21Shot/desc` | ::value2::미터 **안**의 유닛을 상대로 [DamageBonusPercent]이 | ::value2::미터 **이상 떨어진** 유닛을 상대로 [DamageBonusPercent]가 |
| `skill/FugitiveMaceDeserters2/desc` | 타격마다 [Poison] 1, [Corrosion] 1, [Fever] 1을 무작위로 적용합니다. | 타격마다 [Poison] 1, [Corrosion] 1, [Fever] 1 중 하나를 무작위로 적용합니다. |
| `skill/SupremeKnight/desc` | 전투가 끝날 때, 유닛이 [MoveThrough]을(를) 얻습니다. | 전투가 끝날 **때까지** 유닛이 [MoveThrough]을 얻습니다. |
| `skill/SupremeKnight_Skill/desc` | 기술을 초기화합니다. | 기술을 초기화합니다. 이 기술은 [Momentum]를 생성하지 않습니다. |
| `skill/GosenbergElite/desc` | 부대의 [Morale]가 약간 감소했습니다.<br><br>부대가 [Noble] 유닛을 처치하면, 해당 사망으로 [Morale]가 더 부여됩니다. | 부대의 [Morale]가 상당히 감소합니다.<br><br>부대가 [Noble] 유닛을 처치하면, [Morale]를 더 많이 얻습니다. |
| `skill/GosenbergElite/props.descPassiveGroup` | [GROUPTYPE]: 부대가 획득하는 [Morale]가 약간 감소했습니다.<br><br>부대가 [Noble] 유닛을 처치하면, 해당 사망으로 [Morale]가 더 부여됩니다. | [GROUPTYPE]: 부대가 획득하는 [Morale]가 상당히 감소합니다.<br><br>부대가 [Noble] 유닛을 처치하면, [Morale]를 더 많이 얻습니다. |
| `skill/IntrepidTroup/desc` | 첫 번째 라운드 동안, 귀족 경비대가 추가 [DamageBonusPercent]를 ::percent_value1:: 주지만, 그들이 [DamageTakenPercent]가 ::percent_value2:: 증가합니다. | 귀족 경비대가 [DamageBonusPercent]를 ::percent_value1:: 더 주지만, [DamageTakenPercent]가 ::percent_value2:: 증가합니다. |
| `skill/IntrepidTroup/props.descPassiveGroup` | [GROUPTYPE]: 첫 번째 라운드 동안, 귀족 경비대가 추가 [DamageBonusPercent]를 ::percent_value1:: 주지만, 그들은 [DamageTakenPercent]가 ::percent_value2:: 증가합니다. | [GROUPTYPE]: 귀족 경비대가 [DamageBonusPercent]를 ::percent_value1:: 더 주지만, [DamageTakenPercent]가 ::percent_value2:: 증가합니다. |
| `skill/BeltAccBurnCloak/desc` | 근처에서 [Burning]이 적용된 적이 죽으면, 유닛이 ::value1::턴 동안 [PitDodge] 및 [Victorious]를 얻습니다. | [Burning]이 적용된 적이 이 유닛에 인접한 상태에서 죽으면, 유닛이 ::value1::턴 동안 [Victorious] 및 다음 공격 1회를 회피하는 [PitDodge]를 얻습니다. |
| `item/BeltHorseMomentum/name` | 농민 깃털 | **꿩 깃털** |
| `skill/BeltHorseMomentum/desc` | 전투의 첫 번째 움직임으로 추가 [Momentum]를 ::value:: 생성합니다. | [MomentumPassive]를 보유하면, 전투의 첫 번째 움직임으로 추가 [Momentum]를 ::value:: 생성합니다. |
| `skill/Exhorted/desc` | **범위 안의 유닛과** 모든 아군이 ::value1::라운드 동안 [Zeal] 상태가 됩니다. | **이 유닛과** 범위 안의 모든 아군이 ::value1::라운드 동안 [Zeal] 상태가 됩니다. |
| `skill/GeneralStrike/desc` | 해당 안의 유닛과 ::dist::미터 안의 모든 아군이 | 이 유닛과 ::dist::미터 안의 모든 아군이 |
| `skill/ImpetuousStrike/desc` | 대상의 무기에만 [Lassitude] **상태가 됩니다.** | 대상의 무기에 **맞는** [Lassitude]**을 얻습니다.** |
| `skill/SettingCharge/desc` | ::value1::미터 뒤로 밀며**며**, | ::value1::미터 뒤로 밀며, |
| `skill/SkillfullMutilation/desc` | [Movement] **후** ::percent_value2::를 회복합니다. | [Movement] **의** ::percent_value2::를 회복합니다. |
| `skill/AnimAccSauvage/desc` | 한 라운드에 이 유닛이 처음으로 받을 때, [AnimalMarkedBonus] 및 [Savagery]을 ::rageNb:: 얻습니다. | 한 라운드에 이 유닛이 처음으로 피해를 받으면, [AnimalMarkedBonus]를 ::rageNb:: 얻고 [Savagery]를 얻습니다. |
| `skill/PitH1_4_HitStun/desc` | 유닛이 타격당하면, 라운드가 끝날 때까지 [Stun]합니다. | 유닛이 타격당하면, 라운드가 끝날 때까지 [Stun]을 얻습니다. |

#### 11-2. Behavior mismatches, values & signs — export, 14 items

Text that contradicted the actual in-game behavior was aligned to the code (Vulnerability↔Breach, percentage↔flat amount, decrease↔increase, greater-than↔at-least, etc.).

| Location | Before | After |
|---|---|---|
| `skill/LanceAlazar/desc` | ::value1::라운드 동안 [Vulnerability]을(를) 적용합니다. | ::value1::라운드 동안 [Breach]을 적용합니다. |
| `skill/ChargedShot/desc` | [Health]의 ::value1::%만큼 피해를 받습니다. | ::value1::만큼 피해를 받습니다. |
| `skill/SnowIris/desc` | **[Dying] 아군 하나를** 치유하고 **해당 아군이 보유한** 최대 [Health]의 ::value1::%를 얻습니다.<br>모든 [Poison], [Bleeding], [Burning] 중첩을 제거합니다. | [Dying] **상태를** 치유하고, **자신의** 최대 [Health]의 ::value1::%를 얻습니다.<br>모든 [Poison]·[Bleeding]·[Burning] 중첩을 제거합니다. |
| `skill/Comfrey/desc` | **[Dying] 아군 하나를** 치유하고 **해당 아군이 보유한** 최대 [Health]의 ::value1::%를 얻습니다.<br>모든 [Poison], [Bleeding], [Burning] 중첩을 제거합니다. | [Dying] **상태를** 치유하고, **자신의** 최대 [Health]의 ::value1::%를 얻습니다.<br>모든 [Poison]·[Bleeding]·[Burning] 중첩을 제거합니다. |
| `skill/AxeBeast/desc` | **유닛에게** 남은 [Health]이 ::value1::%를 넘는다면, | **대상의** 남은 [Health]이 ::value1::%를 넘는다면, |
| `skill/MouAccAlone/desc` | [DamageTakenPercent]가 ::percent_value2:: **감소**합니다 | [DamageTakenPercent]가 ::percent_value2:: **증가**합니다 |
| `skill/SteelAndHoof/desc` | 유닛에게 공격이 적중되면, **공격자에게 &lt;skill&gt;Horse_Attack&lt;/skill&gt;을(를) 발동하고, [Deflection]을(를) 얻습니다.** | 유닛에게 공격이 적중되면 **[Deflection]을 얻습니다. 공격자가 인접해 있으면**, 공격자에게 &lt;skill&gt;Horse_Attack&lt;/skill&gt;을(를) 발동합니다. |
| `skill/RefinedMechanism/desc` | [Movement]을(를) ::value1:: 소모하여 | [Movement]을 ::value1::**의 2배만큼** 소모하여 |
| `skill/MouAccMomBleed/desc` | ::value:: **넘게** 보유한 상태에서 | ::value:: **이상** 보유한 상태에서 |
| `skill/MouAccMomBurn/desc` | ::value:: **넘게** 보유한 상태에서 | ::value:: **이상** 보유한 상태에서 |
| `skill/OilAntiHorse/desc` | 최대 [Health]이 **유닛보다 더 많은** 대상을 상대로 | 최대 [Health]이 **이 유닛 이상인** 대상을 상대로 |
| `skill/OilMomentumStrike/desc` | ::value1::미터 **넘게** 이동했다면 | ::value1::미터 **이상** 이동했다면 |
| `skill/ValorousAdventurer/desc` | 유닛의 [Stability]이 ::percent_value1::**보다 높다면**, [DamageBonusPercent]이(가) ::percent_dmg1:: 증가합니다. 그렇지 않고 유닛의 [Stability]이 ::percent_value2::**보다 높다면**, [DamageBonusPercent]이(가) ::percent_dmg2:: 증가합니다. | 유닛의 [Stability]이 ::percent_value1:: **이상**이면, [DamageBonusPercent]가 ::percent_dmg1:: 증가합니다. 그렇지 않고 유닛의 [Stability]이 ::percent_value2:: **이상**이면, [DamageBonusPercent]가 ::percent_dmg2:: 증가합니다. |
| `skill/ValorousAdventurer/levels/line0/desc` | … ::percent_value1::**보다 높다면** … ::percent_value2::**보다 높다면** …<br><br>전투 동안 유닛의 [Stability]이 ::percent_value3:: 미만으로 떨어지지 않는 한 기술의 효과가 두 배가 됩니다. | … ::percent_value1:: **이상**이면 … ::percent_value2:: **이상**이면 …<br><br>전투 동안 유닛의 [Stability]이 ::percent_value3:: 미만으로 떨어지지 않는 한 기술의 효과가 두 배가 됩니다. |

#### 11-3. Restoring the lost "Max Health" (최대) — export, 17 items (18 spots)

In the 49836 update Shiro removed the `[MaxHealth]` token and merged it into `[Health]` (the FR original lost it the same way), so the "**max**" in phrases meaning "N% of max Health" disappeared. The actual behavior is based on max Health, so "최대 (max)" was restored (confirmed against the older `[MaxHealth]` build).

| Location | Before | After |
|---|---|---|
| `skill/CagedZombie/desc` | … [Health]의 ::percent_value::에 해당하는 피해를 … [Slowdown]를적용합니다. | … **최대** [Health]의 ::percent_value::에 해당하는 피해를 … [Slowdown]을 ::value1:: 적용합니다. |
| `skill/DaggerSpe5Skill2/desc` | [Health]의 ::value2::% | **최대** [Health]의 ::value2::% |
| `skill/DefenseBeast/desc` | [Health]이 [Health]의 ::value2::% | [Health]이 **최대** [Health]의 ::value2::% |
| `skill/FistSpe5Skill3/desc` | 즉시 [Health]의 ::value1::% | 즉시 **최대** [Health]의 ::value1::% |
| `skill/MonstrousSkin/desc` | [Health]의 ::maxDmgPercent::% | **최대** [Health]의 ::maxDmgPercent::% |
| `skill/OilApothecary/desc` | 아군 옆에서 턴을 마치고 교전하지 않을 때마다, [Health]의 ::value1::%만큼 **해당 아군을** 치유합니다. | 아군 옆에서 턴을 마치고 교전하지 않을 때마다, **그 아군을 최대** [Health]의 ::value1::%만큼 치유합니다. |
| `skill/HuntBonusTwoDamaged/desc` | 동물 집단의 ::count::유닛이 **남은** [Health]의 ::hp::%**와** [Fury] **상태로** 전투를 시작합니다. | 동물 집단의 ::count::유닛이 **최대** [Health]의 ::hp::% **상태로** [Fury]**를 얻고** 전투를 시작합니다. |
| `skill/PoisonTransmission/desc` | [Health]의 ::n2::% | **최대** [Health]의 ::n2::% |
| `skill/Rally/desc` | [Health]의 ::heal::% | **최대** [Health]의 ::heal::% |
| `skill/BeltAccBlockTerror/desc` | [Health]의 ::value1::% | **최대** [Health]의 ::value1::% |
| `skill/BeltAccHealCostly/desc` | [Health]의 ::val1::% | **최대** [Health]의 ::val1::% |
| `skill/PitH1_BossPassive/desc` | [Health]의 ::value1::% | **최대** [Health]의 ::value1::% |
| `skill/Pit04Battle04Skill01/desc` | [Health]의 ::value1::% | **최대** [Health]의 ::value1::% |
| `status/HealingSmoke/desc` | [Health]의 ::value::% | **최대** [Health]의 ::value::% |
| `status/Cramp/desc` | [Health]의 ::percent_value:: | **최대** [Health]의 ::percent_value:: |
| `status/Inhalation/desc` | [Health]의 ::percent_value:: | **최대** [Health]의 ::percent_value:: |
| `status/Censer_lvl12_status/desc` | [Health]의 ::percent_value:: | **최대** [Health]의 ::percent_value:: |

#### 11-4. `%` duplication cleanup — export, 5 items

The `::percent_valueN::` · `::percent::` · `::percent_dmgN::` tokens **already contain the `%` sign**, so appending a `%` makes the game display `%%`. Numeric-only tokens such as `::valueN::` and `[ATTR_n]`, on the other hand, do need an explicit `%`.

| Location | Before | After |
|---|---|---|
| `skill/ImpenetrableRampart/desc` | 피해의 ::percent_value1::**%**를 흡수합니다. | 피해의 ::percent_value1::를 흡수합니다. |
| `skill/ImpenetrableRampart/levels/line0/desc` | 피해의 ::percent_value1::**%**를 흡수합니다. | 피해의 ::percent_value1::를 흡수합니다. |
| `bonus/WorldBallistaFirerateBonus/desc` | ::percent_value::**%** | ::percent_value:: |
| `counter/TavernFactorComfortSales/desc` | +**%**::percent:: | +::percent:: |
| `counter/TavernFactorClientPriceTolerance/desc` | +::percent::**%** | +::percent:: |

#### 11-5. Horseman skill-tree goals, skill descriptions & UI labels — export 20 items · texts 1 item

The Horseman skill-tree goals had missing conditions, values and faction wording, and some skill descriptions needed correction; all were fixed against the originals (EN/FR). Each goal's unlock page and upgrade page shared the same defect, so both were corrected together. The wording of the **16 Horseman goal pairs was also unified** — conditional phrasing ("when/if …") was rewritten as the **goal-statement form** matching the FR originals (all imperative), the gauge tokens `[Stability]`/`[Momentum]` were **kept as-is** (the game substitutes them at runtime with the display names 「안정」/「기세」), comparison wording ("넘게"/"최소") with **이상/이하/미만**, and the turn verb "끝냅니다" with **「마칩니다」**.

| Location | Before | After |
|---|---|---|
| `skill/EnragedCruelty/desc` · `levels/line0/desc` | 밀기에 당한 유닛은 같은 양의 피해를 받습니다. | 밀려난 대상이 부딪친 다른 유닛은 같은 양의 피해를 받습니다. |
| `goal/HorsemanSkilltree14/desc` · `_upgrade` | [Stability]이 ::validateCond[0].subCond[0].val(%):: 넘게 있으면 피해를 줍니다. | [Stability]이 ::validateCond[0].subCond[0].val(%):: **미만인 상태로** 피해를 줍니다. |
| `texts` `unit_info/skill_goal_unlock` · `skill_goal_upgrade` | 해제 대상 / 업그레이드 대상 | 해금 조건 / 업그레이드 조건 |
| `goal/HorsemanSkilltree11/desc` · `_upgrade` | [Momentum]이(가) … 넘게 있으면 피해를 줍니다. | [Momentum]이(가) … **이상인 상태로** 피해를 줍니다. |
| `goal/HorsemanSkilltree33/desc` · `_upgrade` | 아군에게 인접해 있는 동안 공격받습니다. | 아군 한 명에게 / 아군 두 명에게 인접해 있는 동안 공격받습니다. |
| `skill/Adaptation/desc` · `levels/line0/desc` | 라운드당 자세를 한 번 이상 바꿀 수 있습니다. | 라운드당 자세를 여러 번 바꿀 수 있습니다. |
| `skill/BeltAccMultipleHit/desc` | 적을 한 명 이상 타격할 때마다 | 적을 여러 명 타격할 때마다 |
| `goal/HorsemanSkilltree34/desc` · `_upgrade` | 교단의 대리인 무리를 물리칩니다. | 심문단, 경비대, 왕의 기사단, 군단을 상대로 전투에서 승리합니다. |
| `goal/HorsemanSkilltree22/desc` · `_upgrade` · `HorsemanSkilltree24/desc` · `_upgrade` | 적 ::validateCond[0].val::명 이상에게 / 각기 다른 적 ::validateCond[0].val::명에게 | 전투·턴 동안 각기 다른 적 ::validateCond[0].val::명 이상에게 |
| `bonus/Gosenberg_1_SportMastery/desc` | ::percent_value:: | ::percent:: |
| `tutorial/TutoAdvancedClasses_Horseman/texts/line0/desc` | 자동을 | 자동으로 |
| `goal/HorsemanSkilltree12/desc` · `_upgrade` | [Stability]이 ::validateCond[0].subCond[0].val(%):: 넘게 있으면 피해를 줍니다. | [Stability]이 ::validateCond[0].subCond[0].val(%):: **이상인 상태로** 피해를 줍니다. |
| `goal/HorsemanSkilltree13/desc` · `_upgrade` | 인접한 적이 ::validateCond[0].subCond[0].val::명 이상**이면** 턴을 마칩니다. | **적** ::validateCond[0].subCond[0].val::명 **이상에게 인접한 상태로** 턴을 마칩니다. |
| `goal/HorsemanSkilltree15/desc` · `_upgrade` | **전투를 중단하고** 적 한 명에게 인접한 상태로 턴을 마칩니다. | **교전하지 않은 채** 적 한 명에게 인접한 상태로 턴을 마칩니다. |
| `goal/HorsemanSkilltree23/desc` · `_upgrade` | 한 라운드 동안 **최소** 적 ::validateCond[0].val::명에게 공격받습니다. | 한 라운드 동안 적 ::validateCond[0].val::명 **이상**에게 공격받습니다. |
| `goal/HorsemanSkilltree25/desc` · `_upgrade` | … ::validateCond[0].subCond[0].val::개 이상 적용된 상태로 한 턴 이상을 **끝냅니다**. | … ::validateCond[0].subCond[0].val::개 이상 적용된 상태로 한 턴 이상을 **마칩니다**. |
| `goal/HorsemanSkilltree31/desc` · `_upgrade` | 한 라운드 동안 ::validateCond[0].subCond[1].val::회 **넘게 타격받지 않습니다**. | 한 라운드 동안 ::validateCond[0].subCond[1].val::회 **이하로 타격받습니다**. |
| `goal/HorsemanSkilltree32/desc` · `_upgrade` | [Stability]이 ::validateCond[0].subCond[0].subCond[0].val(%):: 미만인 상태로는 한 턴도 끝내지 않고 전투를 마칩니다. | 전투 동안 [Stability]이 ::validateCond[0].subCond[0].subCond[0].val(%):: 미만인 상태로는 **턴을 마치지 않습니다**. |
| `goal/HorsemanSkilltree35/desc` · `_upgrade` | … ::validateCond[0].subCond[0].val::가지 이상의 보너스 유형이 적용된 상태로 한 턴 이상을 **끝냅니다**. | … ::validateCond[0].subCond[0].val::가지 이상의 보너스 유형이 적용된 상태로 한 턴 이상을 **마칩니다**. |
| `goal/HorsemanSkilltree4/desc` | 단일 공격으로 ::validateCond[0].val::**유닛을** 처치합니다. | 단일 공격으로 **유닛** ::validateCond[0].val::**명을** 처치합니다. |
| `skill/MercilessHerald/desc` · `levels/line0/desc` | … ::percent_value1::**에 도달하면** … | … ::percent_value1:: **이하로 떨어지면** … |

> All 100 rows above were confirmed against the in-game code (script) or the 9-language originals. Items already handled for the same reason (the "찢긴 상처" spacing, the "광란" max-Health reinforcement, and the "준비 완료" `%` duplication) were processed without new rows.
> "Merciless Herald" (`skill/MercilessHerald`) triggers in code when **stability falls to 50% or below (25% for Lv2)** of the maximum, but the original and all nine localizations say "reaches", so the original itself disagrees with the code. The KO text faithfully followed the original and is not a mistranslation; only the **Korean** was adjusted to match the code ("or below"); the original and other languages are left untouched.

### 12. Additional fixes in v3.6.1

Six mistranslations found in **Rygel's Curse** DLC item and observation text. They were confirmed against the in-game code and the multilingual originals (EN·FR and seven more), bringing `export_ko.xml` from **1041 to 1046 nodes** and `texts_ko.xml` from **34 to 35 nodes** (`data.cdb` 10 is unchanged).

| # | Type | Location | Before | After |
|---|---|---|---|---|
| 1 | texts | `ui/werewolvesLab/rest_research_detail` | 발견한 부대: | **부대가 발견한 것:** |
| 2 | export | `element/A2SettingManager/dialog/MissionDescEndFight/text` | …**알로르**를 공격합니다. | …**아호르**를 공격합니다. |
| 3 | export | `element/A2KnightAttacked/dialog/Start/text` | 삼림지가 시체들을 **재활용하기** 시작했습니다. | 삼림지가 시체들을 **거두어들이기** 시작했습니다. |
| 4 | export | `skill/WerewolfGoodHearing/desc` | **매복 공격할 때**, … [Surprised]을 **보유하지 않습니다.** | **매복 공격을 당하면**, … [Surprised] **상태가 되지 않습니다.** |
| 5 | export | `item/CenserLegendaryArenaA2/desc` | …두 개를 **약탈당하고** 나서, | …두 개를 **압수당하고** 나서, |
| 6 | export | `item/Axe2HUncoRoyalKnights/desc` | …알라자르에서 **복수를 위해** 되살아났습니다. | …알라자르에서 **기세등등하게** 되살아났습니다. |

**Why each was changed**

- **① Rest report (field lab)** — the "discovered" heading on the rest-report screen. Of the nine languages only Korean reads "발견한 부대" (i.e. the troop *that was* discovered), swapping subject and object. Corrected to follow the original structure ("부대가 발견한 것" — *what the troop discovered*).
- **② 알로르 → 아호르** — the name of Rygel's village. Eight other spots in the Korean text say `아호르`; only this line said `알로르` (FR original: `Ahor`).
- **③ 재활용 → 거두어들이기** — the text shown when observing a corpse site on the map. The image is the forest "reclaiming and absorbing" the bodies, matching EN `reclaim` / FR `absorber` (to reclaim / absorb); '재활용' (recycling) carries a waste-disposal connotation and was off.
- **④ Hypersensitive Hearing description** — the skill **name is fine**; only the **direction of the ambush** was fixed. `[Surprised]` is a status applied to the side that is *ambushed*, so it should read "when **ambushed** … does not become [Surprised]", not "when ambushing … does not hold [Surprised]" (EN `In case of an ambush` / FR `En cas d'embuscade`).
- **⑤ Legendary censer** — the royal knights taking the censer is EN `confiscated` / FR `confisquer` (to confiscate), but Korean alone said '약탈' (loot). All nine languages use "confiscate".
- **⑥ Royal Knights axe** — EN `back with a vengeance` (an idiom — "returning with renewed force") / FR `font leur grand retour` (a grand return) was translated literally as '복수' (revenge), which is wrong → **기세등등하게** ("in high spirits / with renewed vigour").

## How it is built & verified

The mod is not hand-edited XML; patches are **generated automatically from a single rule table** that collects every change.
On each build the following are verified, and nothing is emitted if any check fails.

1. Well-formedness of every generated XML fragment
2. Consistency after sequentially applying the fragments to the original document (exactly one target tag per node)
3. No leftover mistranslated phrases
4. Zero remaining particle errors (the result is re-scanned against display names)
5. Duplicate-id targets (same node name in other sheets) are not affected

## Patch format

- Does not overwrite the game files; only the **changed nodes** are replaced (the launcher merges into the XML read from `res.pak`).
- `export_ko.xml` is addressed by sheet+id, `texts_ko.xml` by xpath.
- `data.cdb` only augments the `skill` sheet's `props.tooltipStatus` array (`cdbPatch`).
- Because this mod edits `texts_ko.xml`, it needs a recent **WTMM** that handles the game's custom markup (`<::color0::>` etc.).

## Apply / Rollback

### Apply
1. If a previous version is applied, untick it in WTMM and press **Apply Changes** first.
2. Drop in the new zip, tick it, press **Apply Changes**, then launch the game.

> If you update with the same file name/version, untick then re-tick it and press **Apply Changes** to re-apply.

### Rollback
Untick the mod in WTMM and press **Apply Changes** to restore the original (vanilla) translation.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0.0 | 2026-11-24 | Initial release. 1 untranslated + 6 mistranslations + 1 clarification = 8 fixes. |
| v1.2.0 | 2026-12-01 | The 8 fixes finalized (incl. the Prison Wine clarification). |
| v2.0.0 | 2026-12-02 | Greatly expanded individual fixes; global particle (이/가) correction introduced. |
| v3.0.0 | 2026-12-02 | Global particles rewritten around **automatic token-display-name mapping** (이/가 · 을/를 · 은/는 · 과/와, 413 spots). |
| v3.1.0 | 2026-12-05 | Unified the '선수상' figurehead suffix + fixed the Hector quest text. |
| v3.2.0 | 2026-12-06 | Fixed the tavern shift-report mistranslation. |
| v3.3.0 | 2026-12-09~10 | Applied 540 items from a full mistranslation review (+ 8 spacing fixes). |
| v3.4.0 | 2026-12-10 | Re-translated the Codex series — 28 entries. |
| v3.5.0 | 2026-12-11 | Support for the new game version (v1.0.49836, Knights of Fardensa) — rebuilt against the new base (export 933) and re-confirmed 494 particle fixes. |
| v3.5.1 | 2026-12-16 | Werewolf rest-warning mistranslation, Burning mastery description, 30 new mistranslations, insignia description, 10 skill tooltip statuses (data.cdb), Tules dative fix, and "장학생" → "대학생" naming fix (export 970 / texts 32 / data.cdb 10). |
| v3.6.0 | 2026-12-20 | Knights of Fardensa DLC & non-DLC skill mistranslations and behavior mismatches, "max Health" (최대) restoration, `%` duplication cleanup, Horseman skill-tree goal condition/wording fixes **and wording unification**, and "Merciless Herald" description correction (export 1041 / texts 34 / data.cdb 10). |
| **v3.6.1** | 2026-12-27 | Six Rygel's Curse DLC mistranslations — rest-report "discovered" heading, village name `알로르`→`아호르`, corpse-observation `재활용`→`거두어들이기`, Hypersensitive Hearing ambush direction, censer `약탈`→`압수`, axe `복수`→`기세등등` (export 1046 / texts 35 / data.cdb 10). **Current version.** |

---

Questions or bug reports: please use **Issues** or leave a comment.
