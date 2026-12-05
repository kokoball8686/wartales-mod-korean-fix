# Korean Translation Fix — Untranslated / Mistranslations / Non-standard Notation / Particles (Comprehensive) (v3.2.0)

**English** · [한국어](README.ko.md)

A Korean translation patch that auto-corrects particle markers (이/가, 을/를, 은/는, 과/와) and fixes mistranslations.

## Installation / Download

1. Download the latest `korean-fix.zip` from this repository's **Releases**.
2. Launch **WTMM** (Wartales Mod Manager) and put the zip into WTMM's `mods` folder (drag and drop onto the window also works).
3. Check this mod in the list and press **Deploy**.
4. To revert, turn this mod Off in WTMM or delete (Uninstall) it.

> Environment: **WTMM launcher** · **Wartales v1.0.48274** · mod package `korean-fix.zip` (v3.2.0, id `legbreaker.ko-fix3`)

---

> Target game: **Wartales** (Shiro Games), v1.0.48274 (P2P)
> Targets: **`lang/export_ko.xml`** + **`lang/texts_ko.xml`** inside `res.pak`
>   - `export_ko.xml`: replace whole sheet+id nodes — **414 nodes total** (of which **359** are particle-fix nodes)
>   - `texts_ko.xml`: replace whole `//t[@id]` xpath nodes — **16 nodes total**
> Written: 2026-11-24 (v1.0.0) / Last updated: 2026-12-06 (v3.2.0) / Artifact: korean-fix.zip (v3.2.0, id `legbreaker.ko-fix3`, author `legbreaker`, 30,141 bytes)
> Generator: work/_make_jackob_otrans_v3.py
> Related work log: Documents/작업일지.md §13-33 (session 30) → §13-67 (session 63)
> Changelog: document **§11 at the very bottom** — new changes go below (ascending date, oldest→newest), not at the top

> Note: This document consolidates the records of all versions from v1.0.0 to v3.2.0 into a single document.

This document is the record of correcting the **untranslated text, mistranslations, non-standard notation, and particle errors** of the Wartales Korean translation as a **single JACKOB mod**.
The latest mod **v3** (`legbreaker.ko-fix3`) **succeeds (and includes)** v1.2.0 (8 items)·v2.0.0 (붐민호 selection)·the global particle correction,
and **fully rewrote the global particle correction from "4 hardcoded patterns" to "token → display-name auto-mapping + batchim computation."**

Only confirmed and verified facts are stated.

---

## 0. Summary (TL;DR)

| Item | Content |
|---|---|
| Fix scope | `export_ko.xml` **414 nodes** (particle fixes 359 + v3.1.0 figureheads/quest 5) + `texts_ko.xml` **16 nodes** |
| [A] v1.2.0 kept | **8 items** — item/등 받침대 ("back rest", untranslated), bonus (6 mistranslations), skill/감옥 포도주 ("prison wine", description clarification) |
| [B] new individual fixes | **48 items** — 붐민호 (Boom-min-ho) selection (41 individual replacements + 2 whole) + v3.1.0 figurehead suffixes 4 + Hector requirement text 1. Succeeded from v2 |
| **[C] global particle correction** | **413 places / 104 tokens** — `이/가`·`을/를`·`은/는`·`과/와` + literal `이(가)/을(를)` after tokens |
| [D] texts_ko.xml | **16 items** — UI strings 11 + 붐민호 whole 4 + v3.2.0 tavern shift-report 1 |
| Key points vs v2 | ① abandon hardcoding → **auto-mapping** (blocks recurring omissions) ② extend to **을/를·은/는·과/와** ③ include the v2-omitted token (`DamageReducePercent`) and objective case (`CritHitPercent]을`) |
| 7.png fix | `[DamageReducePercent]이` → **`[DamageReducePercent]가`** (received damage-ga) |
| 8.png fix | `[CritHitPercent]을` → **`[CritHitPercent]를`** (critical hit-reul) |
| v3.2.0 fix | Tavern shift-work report `gain_speciality` — "특선 요리 … 해제했습니다" → **"특기 … 획득했습니다"** |
| ambiguous | **0** — `[Inhalation]`/`[Lucky]` display names confirmed by in-game observation (§6) |
| Patch method | JACKOB **`xmlMerge`** (`JACKOB_XML_PATCH_V1`) — export by sheet+id, texts by xpath |
| Verification | fragment well-formed + replacement simulation + remaining mistranslations (1 normal DrinkMate) + **0 remaining particles** + texts duplicate-id target check → **all pass** |
| In-game check | **confirmed working** (user, 2026-12-02) |
| Rollback | Turn mod Off / Uninstall in WTMM → restore vanilla |
| Premise (important) | Since it touches `texts_ko.xml`, a **WTMM markup-masking regex fix is required** (§10) |

Key line:
> If v1.2.0 was "8 items with clear verification," v2 is a **comprehensive edition** that re-judged the 붐민호 patch against the EN original and pulled in global particles,
> and v3 rewrites global particles as a **deterministic auto-correction that reads a token's display name and computes the particle from its batchim**,
> so it catches everything without omission — from "tokens sharing the same display name being missed" (`DamageReducePercent`) to "a different particle family" (`을/를`).

---

## 1. Lineage — v1.0.0 → v1.2.0 → v2.0.0 → v3.x

### 1-1. v1.0.0 (2026-11-24) — 8 certain items

The first version that fixed three problems of the Wartales Korean translation as a **single JACKOB mod**.

- **(A) 1 untranslated unique description** — `BeltAccPushDistance` (등 받침대, item sheet)'s unique description (flavor) was the
  **English original verbatim**, so a new Korean translation was added. (a case with no Korean translation at all → §4-1-2)
- **(B) 6 mistranslations** — corrected 6 bonus-sheet lines wrongly translated as "removes a negative trait."
  The cause (**translation-memory contamination**) → KO/EN/FR three-way comparison evidence → data (`data.cdb`) evidence are all recorded. (§4-1-1)
- **(C) 1 description clarification** — `S_Captured_7_2` (감옥 포도주, skill sheet)'s non-upgraded/upgraded descriptions were entangled with
  the actual code behavior and confusing, so they were reorganized per the code. (the name matches the original → kept → §4-1-3)

> **Merge·rename**: the above (A) was merged into the existing `한국어오역수정_부정적특성제거` (bonus-6 only), and the name was changed to **`한국어오역수정`**. (id `local.ko-fix`)

### 1-2. v1.2.0 (2026-12-01) — prison-wine clarification added

Added **(C) prison-wine description clarification** to v1.0.0, confirming **8 items**. (id `local.ko-fix`, confirmed working in-game)

### 1-3. v2.0.0 (2026-12-02) — 붐민호 selection + global particles (이/가) comprehensive

- While obtaining and comparing the **붐민호 (BOOM) Korean patch**, many **individual mistranslations, non-standard notation, and global particle errors** were confirmed.
- The 붐민호 patch is based on **old vanilla**, so it diverges from the latest (v148); therefore it was **not merged as-is** but re-judged item by item against the EN original.
- The result was layered onto v1.2.0 and released as a new mod: v2. (id `local.ko-fix2`)
  - A **comprehensive edition** bundling v1.2.0 (8) + 붐민호 selection (43) + **global particle (이/가) correction of 160 nodes** + texts UI (15).
  - However, the global particle correction **hardcoded 4 patterns into code**.

> ⚠️ It touches the **same files (export_ko.xml·texts_ko.xml)** as v2 (`local.ko-fix2`)/`v1.2.0` (`local.ko-fix`), so **do not apply simultaneously**.
> If an earlier version is installed, first Off/Uninstall it, then apply v3.

### 1-4. v3.x (2026-12-02~) — global particles fully rewritten as **auto-mapping**

v2's global particle correction (hardcoded) showed two limitations in in-game testing:

- **7.png — `받은 피해이`**: `[DamageReducePercent]` was **omitted** from v2's patterns (only `DamageTakenPercent`, with the same "받은 피해" display name, existed).
- **8.png — `치명타을`**: v2 handled **only the subjective case 이/가**, and the objective case `을/를` was **out of scope from the start**.

→ Redesigning so that the particle is **determined not by token ID but by the batchim of the display name** is **v3**.
Because it automatically reads and computes the display name, **pattern omissions and family omissions disappear at the root.** (§3)

---

## 2. Comparison basis (4 sources)

The comparison bases used for the 붐민호 selection ([B]) and mistranslation judgments are as follows.

| Symbol | Meaning | Source |
|---|---|---|
| V | Old-vanilla Shiro translation | boomminho repo `b8be798` (game version 137) |
| B | 붐민호 (BOOM) patch | boomminho repo `HEAD` |
| C | Current game v148 Shiro translation | `res/lang` |
| EN | Current v148 English original | `res/lang/*_en.xml` |

- V and C are **both Shiro Games' official Korean**, differing only in **time point (version)**.
- **V↔B** = what BOOM changed / **V↔C** = what Shiro Games later changed itself. C is for judging "whether what BOOM changed has already been handled by Shiro."

**Judgment principles**
1. B (붐민호) is based on old vanilla → differs from the latest C.
2. That doesn't mean B is always better → **many items where B conflicts with the EN original**.
3. Therefore adoption is judged by **comparison with the EN original**, except that **items the user explicitly confirmed "as 붐민호" take priority** (rationale recorded in §4-2).

4-source comparison original: `work/_review_out.txt` / user-selection original: `reference/gdme.md`

---

## 3. Correction principle — token → display-name auto-mapping

In Wartales body text, `[TokenName]` is replaced by the game at runtime with that node's **display name (`<name>`)**.
Therefore the particle attached after a token is deterministically decided by **whether the display name's last syllable has a batchim**.

| Batchim | 이/가 | 을/를 | 은/는 | 과/와 |
|---|---|---|---|---|
| **present** | 이 | 을 | 은 | 과 |
| **absent** | 가 | 를 | 는 | 와 |

- **Display-name map construction**: v3 builds `token_names[nodeID] = {<name> display names}` from the vanilla+[A]+[B] result (**4,558 entries**).
- **Decision**: compute the particle from `last_hangul` (last Hangul syllable) + `has_batchim` (`(ord−0xAC00) % 28 ≠ 0`).
- **Matching regex**: `\[([A-Za-z_]\w*)\](이\(가\)|을\(를\)|이|가|을|를|은|는|과|와)(?![가-힣])`
- **Deferred (ambiguous)**: when the same token ID exists across multiple sheets, display-name candidates diverge, and **the particle decision conflicts**, it is not replaced (to prevent wrong correction). → **0 cases** in v3 (resolved in §6).
- **Unresolved tokens**: pseudo-tokens without `<name>` (`DMG`·`XX`·`LMB`, etc.) cannot be decided → auto-skipped.
- **patch node**: collect **only nodes that differ** from vanilla (particle fixes + [A]/[B] individual fixes).

> Why "listing patterns" as in v2 is dangerous: there are **2** tokens whose display name is "받은 피해" (`DamageReducePercent`·`DamageTakenPercent`), but v2 listed only 1 and missed half. **Automatic computation by display name** structurally has no such pitfall.

---

## 4. `export_ko.xml` modifications

### 4-1. [A] v1.2.0 kept — 8 items

The 8 items of v1.2.0 are **included as-is**. (Detailed rationale below in 4-1-1·4-1-2·4-1-3)

| Sheet | id | Content |
|---|---|---|
| item | `BeltAccPushDistance` | 등 받침대 ("back rest") unique description **untranslated (English)** → added Korean translation |
| bonus | `MisanthropicTroop` | "부정적 특성 취소" (mistranslation) → "반사회적 인격장애자 특성 획득" |
| bonus | `FirecampUpgrade2_Influence` | mistranslation → "영향력을 ::value::씩 획득합니다." |
| bonus | `InfluenceGainAssassinationMission` | mistranslation → "영향력도 ::value:: 생성됩니다." |
| bonus | `InfluenceGainTradeGoods` | 〃 |
| bonus | `InfluenceGainPrisonnersGiven` | 〃 |
| bonus | `InfluenceGainRatNest` | 〃 |
| skill | `S_Captured_7_2` | clarify 감옥 포도주 ("prison wine") description (per code behavior) |

#### 4-1-1. 6 bonus mistranslations — cause (TM contamination) and rationale

**Trigger** — The means **labeled** in Korean as "removes a negative trait" that the user observed in-game were several.
But it started from the doubt whether they actually work.

| In-game control | Displayed name | User's observation |
|---|---|---|
| `G` key | **술친구** ("Drinking Buddy") | "this one seems like it'd actually work" |
| `W` key → Trade & Craft | **흠잡을 데 없는 사람** ("Flawless Person") | "confused whether giving prisoners grants 20 Influence or removes a negative trait" |
| `W` key → Riddles & Wisdom | **구제업자** ("Relief Worker") | "confused whether purging a rats' nest grants 50 Influence or removes a negative trait" |

→ Conclusion: **"confused" is close to the correct answer.** In reality it is **a reward that grants Influence**, and the Korean description is a mistranslation.

**Full survey** — Surveying all items in `res/lang/export_ko.xml` that appear to say "remove a negative/harmful trait" gives **9**.

| Category | id / location | Korean text | Verdict |
|---|---|---|---|
| Normal | `DrinkMate` (L88502) | 최고의 친구 2명이 … 부정적 특성 한 가지 취소 | **Normal (actual mechanism)** |
| Normal | `RepentanceLight` (L91928) | 동료에게서 부정적 특성 하나를 제거 | **Normal (actual mechanism)** |
| Normal | `RepentanceTules` (L91932) | 동료에게서 부정적 특성 하나를 제거 | **Normal (actual mechanism)** |
| Normal | 면죄 ("Absolution") (`FiefdomChurch01*Priest*` `props.tipText`, L8842·L8868) | 동료에게서 해로운 특성 하나를 제거 | **Normal (actual mechanism)** |
| **Mistranslation** | `MisanthropicTroop` (L88505) | … ::value:: 영향력으로 … 부정적 특성 한 가지 취소 | **Mistranslation** |
| **Mistranslation** | `FirecampUpgrade2_Influence` (L88623) | … 영향력을 ::value::씩 … 부정적 특성 한 가지 취소 | **Mistranslation** |
| **Mistranslation** | `InfluenceGainAssassinationMission` (L88866) | … 영향력도 ::value:: … 부정적 특성 한 가지 취소 | **Mistranslation** |
| **Mistranslation** | `InfluenceGainTradeGoods` (L88926) | … 영향력도 ::value:: … 부정적 특성 한 가지 취소 | **Mistranslation** |
| **Mistranslation** | `InfluenceGainPrisonnersGiven` (L88932) | … 영향력도 ::value:: … 부정적 특성 한 가지 취소 | **Mistranslation** |
| **Mistranslation** | `InfluenceGainRatNest` (L88956) | … 영향력도 ::value:: … 부정적 특성 한 가지 취소 | **Mistranslation** |

> **Rationale for the normal family (effectively 2 groups)**: In English/French too, they say "cancel/remove a negative trait."
> - `DrinkMate` EN: `…cancel one negative trait each for ::value:: Influence.` / FR: `…annuler un trait négatif chacun en échange de ::value:: Influence.` → matches.
> - `RepentanceLight`/`RepentanceTules` EN: `Removes a negative trait from a Companion.` → matches.
> - 면죄: in the church/druid priest dialog, `props.customTxt = 면죄`, `props.tipText = 동료에게서 해로운 특성 하나를 제거합니다.` → a choice that actually removes a trait.
> - **뉘우침=면죄 (same service)**: it is **one service** that removes one negative trait from a companion at the fief church. The definition in data is the fief law (`fiefLaw` `RepentanceLight`/`RepentanceTules` → events `Fief_Mandate_RepentanceLight`/`Tules`), and the button label actually pressed in-game is 면죄 (EN original `Absolve`). In `data.cdb`, the events that remove a trait (`learn:false`) are **only these 2, Light/Tules**, so the two notations refer to the same service. (The actual execution logic of 면죄 is hardcoded in `hlboot.dat`, so this is circumstantial evidence.)

**KO/EN/FR three-way comparison (6 mistranslations)** — place each item's **Korean (mistranslation) ↔ English ↔ French** side by side. In all 6, the English/French say "gain Influence."

`MisanthropicTroop` (인간 혐오 부대)

| Language | Sentence |
|---|---|
| KO (mistranslation, L88505) | 관계 화면에서, 적 2명은 **::actionName::** 행동을 하여 ::value::의 영향력으로 `반사회적 인격장애자` **영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88505) | On the Relationships screen, two enemies can use the **::actionName::** action to **gain the `Sociopath` trait for ::value:: Influence.** |
| FR (L88398) | Dans l'écran des Relations, l'action **::actionName::** permet à deux ennemis de **gagner le trait `Sociopathe` en échange de ::value:: Influence.** |
| **Correction** | 관계 화면에서, 적 2명은 **::actionName::** 행동을 하여 ::value::의 영향력으로 `반사회적 인격장애자` **특성을 얻을 수 있습니다.** |

> That is, 인간 혐오 부대 is an ability that **grants the "반사회적 인격장애자" trait to an enemy**, not a trait removal.
> (In Korean, a sentence is appended again after `::value::의 영향력으로`, so even the grammar is broken.)

`FirecampUpgrade2_Influence` (야영지 강화 — 영향력)

| Language | Sentence |
|---|---|
| KO (mistranslation, L88623) | 행복도가 최대일 때, 추가되는 행복도 1포인트마다 **영향력을 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88623) | At maximum Happiness, each additional Happiness point **grants ::value:: Influence.** |
| FR (L88516) | Quand le bonheur est au maximum, chaque point de bonheur supplémentaire **rapporte ::value:: Influence.** |
| **Correction** | 행복도가 최대일 때, 추가되는 행복도 1포인트마다 **영향력을 ::value::씩 획득합니다.** |

`InfluenceGainAssassinationMission`

| Language | Sentence |
|---|---|
| KO (mistranslation, L88866) | 암살 임무를 완료하면 **영향력도 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88866) | Completing an Assassination mission **also generates ::value:: Influence.** |
| FR (L88759) | Réussir un contrat d'Assassinat **génère également ::value:: Influence.** |
| **Correction** | 암살 임무를 완료하면 **영향력도 ::value:: 생성됩니다.** |

`InfluenceGainTradeGoods`

| Language | Sentence |
|---|---|
| KO (mistranslation, L88926) | 교역품을 정가보다 더 높은 가격으로 팔면 **영향력도 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88926) | Selling Trade Goods at a higher price than their list price **also generates ::value:: Influence.** |
| FR (L88819) | Vendre des Marchandises plus chères que leur prix de référence **génère également ::value:: Influence.** |
| **Correction** | 교역품을 정가보다 더 높은 가격으로 팔면 **영향력도 ::value:: 생성됩니다.** |

`InfluenceGainPrisonnersGiven` (in-game label: **흠잡을 데 없는 사람**)

| Language | Sentence |
|---|---|
| KO (mistranslation, L88932) | 포로를 넘기면 **영향력도 ::value:: 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88932) | Turning in prisoners **also grants ::value:: Influence.** |
| FR (L88825) | Livrer des prisonniers **rapporte également ::value:: Influence.** |
| **Correction** | 포로를 넘기면 **영향력도 ::value:: 생성됩니다.** |

`InfluenceGainRatNest` (in-game label: **구제업자**)

| Language | Sentence |
|---|---|
| KO (mistranslation, L88956) | 쥐 소굴을 소탕하면 **영향력도 ::value:: 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88956) | Purging a Rats' Nest **also grants ::value:: Influence.** |
| FR (L88849) | Nettoyer un Nid de rat **rapporte également ::value:: Influence.** |
| **Correction** | 쥐 소굴을 소탕하면 **영향력도 ::value:: 생성됩니다.** |

**TM (translation-memory) contamination pattern** — The Korean sentences of the 6 mistranslations are **two different normal sentence fragments wrongly glued together**.

```
(Fragment A)  영향력을 ::value::씩 …
              ← the normal sentence's first half of FirecampUpgrade2_Influence

(Fragment B)  ::value::의 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.
              ← the normal sentence's second half of DrinkMate (술친구)

(Contaminated result)  … 영향력을 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.
```

- That is, the **first half "grants Influence"** was joined with the **second half "cancels a negative trait"**, flipping the meaning to the exact opposite.
- The fact that the word "영향력" appears **twice** in one sentence and "각각" appears **without context** is the trace of contamination.
- This form commonly arises from **similar-key matching errors** in TM (sentence-reuse)-based translation.

**Data (`data.cdb`) evidence — what is actually given is "Influence"**

| Node | `data.cdb` evidence | Reward |
|---|---|---|
| `InfluenceGainPrisonnersGiven` | L93436 `"bonus": "InfluenceGainPrisonnersGiven", "value": 20` | **Influence 20** |
| `InfluenceGainRatNest` | L93920 `"bonus": "InfluenceGainRatNest", "value": 50` | **Influence 50** |
| `MisanthropicTroop` | L239426 `"id": "MisanthropicTroop"` / `"props": { "fixedValue": 300 }`, desc(FR) = "…gagner le trait Sociopathe en échange de ::value:: Influence." | consume 300 Influence → **gain trait** |
| `FirecampUpgrade2_Influence` | L239777 `"id": "FirecampUpgrade2_Influence"`, `"notes": "Uses only for display purposes"` | display-only Influence reward |

→ The **"20" and "50" the user was confused about are not the cost to remove a negative trait, but the values that grant 20·50 Influence respectively**.
(흠잡을 데 없는 사람 = Influence 20 for turning in prisoners, 구제업자 = Influence 50 for purging a rats' nest.)

#### 4-1-2. item sheet "등 받침대" unique description **untranslated**

**Symptom and cause** — In-game, the description of the **등 받침대** (belt accessory) item was **shown in English**.

- Hypothesis 1: "the Korean exists somewhere but simply isn't showing" → **No**.
- Hypothesis 2: "there is no Korean translation at all" → **Yes**.

That is, the item node's **`<desc>` in `export_ko.xml` held the English original verbatim** (translation missing).
Since the name (`<name>`) is properly Korean, in-game it shows **name in Korean / description in English**.

**Location — the same id exists in two sheets** — `BeltAccPushDistance` exists **in both the item sheet and the skill sheet**. (same name, different purpose)

```
[item sheet — starts L61931]  L65544 ~ L65547
    <BeltAccPushDistance>
        <name>등 받침대</name>
        <desc>Reinforced with wood and metal, this padded belt is easy to put on and relieves the wearer's back pain.</desc>   ← English (untranslated)
    </BeltAccPushDistance>

[skill sheet — starts L80642]  L84777 ~ L84780
    <BeltAccPushDistance>
        <name>등 받침대</name>
        <desc>사용자가 유닛을 밀치는 거리가 두 배로 늘어납니다.</desc>   ← proper Korean (skill effect description)
    </BeltAccPushDistance>
```

→ The in-game **item description** uses the **item sheet** node. The skill sheet is fine, so it is not touched.
Scanning the whole file for `<desc>` starting with a Latin letter, **this was the only missing item description**.

> **Note (same name is intended)**: this id is a pair of the item and the **skill (passive)** it grants.
> **The name is designed identical in both places** — KO `등 받침대` / EN `Back Brace` / FR `Gaine dorsale` (the original is also identical).
> Only `<desc>` differs (item = unique description/flavor, skill = effect description).

**KO/EN/FR comparison and finalized translation**

| Language | Sentence |
|---|---|
| EN (export_en.xml, item L65546) | Reinforced with wood and metal, this padded belt is easy to put on and relieves the wearer's back pain. |
| FR (data.cdb, item desc L55840) | Fabriquée avec des renforts de bois et de métal, cette ceinture rembourrée s'enfile facilement pour soulager le dos. |
| KO (existing, item L65546) | *(English original verbatim — no translation)* |
| **KO (corrected)** | **나무와 금속으로 보강된 이 푹신한 허리띠는 착용하기 간편하며, 착용자의 허리 통증을 덜어줍니다.** |

- The FR original is the basis (French is the source language), and its meaning matches the EN.
- This node is replaced whole, **including both** `<name>` (**등 받침대**, kept) and `<desc>` (corrected).

#### 4-1-3. skill sheet "감옥 포도주" (`S_Captured_7_2`) description clarification

**Trigger — suspicion from the name, the description is even more confusing** — In the 7th-level skill group of a captured-recruit companion, besides `족쇄 채우기` (`S_Captured_5_2`), there is **`감옥 포도주`** (`S_Captured_7_2`).

- **The name** "what wine in prison?" raised mistranslation suspicion → **not a mistranslation**. EN `Prison Wine` / FR `Vin de prison` = "prison (moonshine) wine".
- **The effect description**: non-upgraded/upgraded were mixed together and confusing → needs comparison with code.

**KO/EN/FR original (the original itself is ambiguous)**

| Language | Non-upgraded `<desc>` | Upgraded `<line0><desc>` |
|---|---|---|
| EN (L82160 / L82163) | Attacks of opportunity apply ::value1:: [Corrosion]. Applies [Bleeding] instead to units without armour. | Attacks of opportunity apply ::value1:: [Corrosion] or [Bleeding] if the target has no [Armor].<br/><br/>[DamageBonusPercent] increased by ::value2::% against units with [Corrosion]. |
| FR (data.cdb L190768 / L190799) | Les attaques d'opportunité appliquent ::value1:: [Corrosion]. Applique [Bleeding] aux unités sans armure à la place. | …ou [Bleeding] si la cible n'a pas d'[Armor].<br/><br/>[DamageBonusPercent] augmentés de ::value2::% contre les unités avec [Corrosion]. |

→ **Neither the name nor the description is a translation error.** The EN/FR original itself writes the first sentence of the upgraded description as "if no armor, Corrosion or Bleeding," making it look as if it reverses the non-upgraded rule (a problem with the original wording).

> That is, this item is **not correcting a mistranslation like (B)**, but rather, since **the original itself is a mess**,
> it **polishes the Korean based on the actual code behavior** (readability improvement).

**Actual code behavior (`data.cdb` L190786 script)**

```
function onHit(a) {                    // non-upgraded
    if (a.isOpportunityAttack()) {
        if (a.target.armor <= 0) { a.target.addStatus(Status.Bleeding); }
        else { a.target.addStatus(Status.Corrosion, vars.value1); }
    }
}
function onSkillEval(a) {              // upgraded (level 2)
    if (skill.level == 2) {
        for( t in a.getTargets() ) {
            if( t.target.armor > 0 && t.target.hasStatus(Status.Corrosion)) { t.baseDamageBonus += vars.value2; }
        }
    }
}
```

- **Non-upgraded**: on an opportunity attack — if the target **has no armor, apply [Bleeding]**; if the target **has armor, apply [Corrosion] ::value1::**.
- **Upgraded**: the above effect stays + for a target **that has armor and has [Corrosion]**, damage dealt **+::value2::%** (50%).

→ In short, **"has armor → corrosion, no armor → bleeding"**, and the upgrade only adds **"a damage bonus against a target afflicted with corrosion (= the armor-bearing target)."**

**Change (keep the non-upgraded sentence + add one sentence on the next line for the upgrade)**

| Item | Before (KO) | After (KO) |
|---|---|---|
| Non-upgraded `<desc>` | 기회 공격 시 [Corrosion]을 ::value1:: 적용합니다. 갑옷이 없는 유닛에게는 대신 [Bleeding]을 적용합니다. | 기회 공격 시, 갑옷이 있는 대상에게 [Corrosion]을 ::value1:: 부여하고,<br/>갑옷이 없는 대상에게는 대신 [Bleeding]을 부여합니다. |
| Upgraded `<line0><desc>` | 대상에게 [Armor]이 없다면 기회 공격으로 [Corrosion] 또는 [Bleeding]을 ::value1:: 적용합니다.<br/><br/>[Corrosion]이 적용된 유닛을 상대로 [DamageBonusPercent]가 ::value2::% 증가합니다. | (non-upgraded sentence verbatim)<br/><br/>갑옷이 있으면서 [Corrosion]이 걸린 대상에게 주는 피해가 ::value2::% 증가합니다. |

- The name (`<name>`) **감옥 포도주** is kept.
- The node is replaced whole, **including all of** `<name>` + `<desc>` + `<levels><line0><desc>`.
- The upgraded description **keeps the non-upgraded sentence verbatim and appends just one sentence on the next line** (minimize duplication).

**In-game check** — **2026-12-01**: after applying, **confirmed working** — the non-upgraded/upgraded descriptions of 감옥 포도주 display as intended (user-confirmed).
(Note) This item is classified as **not a mistranslation fix** but as **polishing the Korean based on the actual code** when the original is a mess.

### 4-2. [B] new individual fixes — 43 items (붐민호 selection, succeeded from v2)

**Identical to v2.** Within a node block, after `find-string → replace-string` substitution, **replace the node whole**.

| Sheet | id | Current (v148) | Applied value |
|---|---|---|---|
| unitClass | `Thaumaturge` | 마술사 ("magician") | **비술사 ("occultist")** |
| attribute | `Health` | 체력 ("stamina") | **생명력 ("life")** |
| attribute | `MaxHealth` | 체력 ("stamina") | **최대 생명력 ("max life")** |
| attribute | `Constitution` | 기질 ("temperament") | **건강 ("health")** |
| notify | `NotifyTraitUnlock` | 특성을 해제 ("unlock a trait") | **특성을 획득 ("gain a trait")** |
| notify | `NotifyRecruit` | 동료 발견 / 부대에 들어왔습니다 ("companion found / joined the troop") | **동료 복귀 / 부대에 복귀했습니다 ("companion returned / returned to the troop")** |
| item | `LightHelmetLegendaryDihya` | 디흐야 대부분이 ("most of Dihya") | **디흐야의 왕 ("King of Dihya")** |
| element | `HuntBonus_PrintsFriendly` | 야생 동물이 아닌 것 같습니다 ("doesn't seem a wild animal") | **일반적인 야생 동물은 아닌 것 같습니다 ("doesn't seem an ordinary wild animal")** |
| element | `E1CavePathRoom5IronActivity` | 집어 들기 ("pick up") | **채굴하기 ("mine")** |
| element | `HaragPatrolGuardLeader` | …힘을 보태줘서 고맙다 ("…thanks for lending your strength") | …**협조해줘서** ("…thanks for cooperating") 고맙다 |
| skill | `CaptainSkill` | 부대에게 충격 주기 ("shocking the troop") | **고무하는 울림 ("inspiring resonance")** |
| skill | `JusticeHand` | 대상이 능력으로 ("target by ability") | **대상이 이 기술로 ("target by this skill")** |
| skill | `KnockOut` | 의식 상실 ("loss of consciousness") | **포획 ("capture")** |
| skill | `PrisonerFree` | 도망치세요! ("flee!") | **해방 ("liberate")** |
| skill | `ArterialPrecision` | 정밀한 동맥 ("precise artery") | **동맥 찌르기 ("artery stab")** |
| status | `OnYourGuard` | 경계 태세 ("guard stance") | **반격 태세 ("counter stance")** |
| status | `Bloodthirsty` | 항응고 무기 ("anticoagulant weapon") | **출혈 유발 ("cause bleeding")** |
| status | `Poisoner` | 독성 무기 ("toxic weapon") | **독발린 무기 ("poison-coated weapon")** |
| status | `Replay` | 두 번째 기회 ("second chance") | **행동폭증 ("action surge")** |
| status | `Savagery` | 야만성 ("savagery") | **응징 ("retribution")** |
| status | `Tired` | 피로함 ("fatigue") | **피로 ("tired")** |
| status | `Watchful` | 언제나 경계 ("always vigilant") | **경계 태세 ("guard stance")** |
| trait | `AlazarLover` | 애호가 ("enthusiast") | **태생 ("native")** |
| trait | `EdoranLover` | 애호가 ("enthusiast") | **태생 ("native")** |
| trait | `GosenbergLover` | 애호가 ("enthusiast") | **태생 ("native")** |
| trait | `HaragLover` | 애호가 ("enthusiast") | **태생 ("native")** |
| icon | `DlgFinish` | 완수 ("complete") | **처형 ("execute")** |
| icon | `UnitFleeBattle` | 도망치세요! ("flee!") | **도망 ("flee")** |
| mission | `RatInvasion` | 몰살 ("extermination") | **해충 구제:** ("pest control:") |
| mission | `Ruin` | 위치 찾기 ("find location") | **탐사:** ("explore:") |
| mission | `TrackDown` | 포획하기 ("capture") | **납치:** ("abduct:") |
| mission | `DesignedMission` | 요청한 도움 ("requested help") | **의뢰:** ("commission:") |
| mission | `Harvest` | 수집 ("gather") | **수거:** ("collect:") |
| mission | `Assassinate` | 암살 ("assassinate") | **암살:** ("assassinate:") |
| mission | `Bounty` | 완전한 제거 ("complete elimination") | **섬멸:** ("annihilate:") |
| mission | `BountyAlazar` | 완전한 제거 ("complete elimination") | **섬멸:** ("annihilate:") |
| mission | `BountyGosenberg` | 완전한 제거 ("complete elimination") | **섬멸:** ("annihilate:") |
| mission | `BountyHarag` | 완전한 제거 ("complete elimination") | **섬멸:** ("annihilate:") |
| mission | `BountySkelmar` | 완전한 제거 ("complete elimination") | **섬멸:** ("annihilate:") |
| mission | `WeeklyBounty` | 완전한 제거 ("complete elimination") | **섬멸:** ("annihilate:") |
| fiefMission | `MissionAudience_44` | 완전한 제거 ("complete elimination") | **섬멸:** ("annihilate:") |

**붐민호 whole-value application (2 items)**: `element/LaheartEndLaheart`, `element/SheepFisheryRefugeeWoman`

#### 붐민호 adoption **confirmed** (conflicts with the EN original but user decision takes priority — rationale recorded)

Below are items that conflict with the EN original but the user **finally confirmed "as 붐민호."** (record preserved)

| Node/ID | Applied value (붐민호) | EN original | Note |
|---|---|---|---|
| `icon/DlgFinish` | 처형 | **Finish** | UI button meaning "complete". "처형" ("execute") is excessive |
| `skill/PrisonerFree` | 해방 | **Run!** (skill name) | skill display name is "Run!" |
| `skill/KnockOut` | 포획 | **Knock Out** (skill name) | "포획" is a description phrasing |
| `item/LightHelmetLegendaryDihya` | 디흐야의 왕 | most **dihyas** (plural) | "왕" ("king") is not in the original |
| `notify/NotifyRecruit` | 동료 복귀 / 부대에 복귀 | found / **joined** | original is "joined" |
| `trait/*Lover` ×4 | 태생 | **Enthusiast** | original is "애호가" |
| `status/Poisoner` | 독발린 무기 | **Poisoned Weapon** | "독발린" is non-standard notation |

5 items confirmed with naturalness priority: `mission/Harvest` (수거:), `mission/Assassinate` (암살:),
`@ambush_roaming`·`@attack_surprise_roaming` (기습!), `@gain_companion` (word order), `skill/ArterialPrecision` (동맥 찌르기).

#### Not adopted (intentionally excluded)

| Item | Decision | Reason |
|---|---|---|
| `자치군` → `백작령` | **kept (not adopted)** | In lore, places ruled by a count and not are mixed, so a blanket global `백작령` is wrong. EN also distinguishes `County`/`Province`/`Region`/`Territory`/`Archipelago` |
| `data.cdb` balance 31 items | **all excluded** | balance-breaking → respect vanilla |
| `names.yml` character names | **not included** | out of scope |

> **[Future task] Option C (contextual branching)**: only count-less regions (틸트렌 etc.) as `자치군`, count-held regions (아르트·오르만스·라이겔) as `백작령`.
> However, ~82 places in generic text require tracing each quest to determine the region, so the workload is large.

### 4-3. [C] global particle auto-correction — 413 places / 104 tokens (359 nodes)

Computes the particle from the token display name's batchim to correct the **four families 이/가·을/를·은/는·과/와** and the
**literal `이(가)/을(를)` after tokens**. (v2 was 이/가 only, 4 patterns)

**Top corrected tokens (count)**

| Token | Display name | Count |
|---|---|---|
| `DamageBonusPercent` | 피해 ("damage") | 118 |
| `DamageTakenPercent` | 받은 피해 ("received damage") | 40 |
| **`DamageReducePercent`** | 받은 피해 ("received damage") | **24** ← 7.png cause (v2 omission) |
| **`CritHitPercent`** | 치명타 ("critical hit") | **23** ← 8.png cause (을→를, out of v2 scope) |
| `CritHitDamageBonusPercent` | 치명 피해 ("critical damage") | 23 |
| `Armor` | 갑옷/기본 갑옷 ("armor/base armor") | 12 |
| `Fervor` | 열의 ("fervor") | 12 |
| `Fief_Currency_Power` / `Fief_Currency_Money` | 권력/금화 ("power/gold") | 8 / 8 |
| `Fief_Val_Happy` | 행복도 ("happiness") | 6 |
| `Loaded` | 장전 ("loaded") | 5 |
| `BeastInfluence` | 야수 영향력 ("beast influence") | 5 |
| … (total **104 tokens**) | | **413** |

- **Literal `이(가)/을(를)` confirmed after tokens: 118 cases** (e.g. `[Loaded]을(를)`).
- `DamageBonusPercent` was corrected widely because its per-sheet display name is consistently `피해` (no batchim → 가/를).

---

## 5. `texts_ko.xml` modifications — [D] 16 items

`texts_ko.xml` has a `<t id="…">` structure, so it uses **xpath (`//t[@id='…']`) to replace the node whole**.

### 5-1. Individual replacements — 11 items (succeeded from v1·v2)

| id | Current (v148) | Applied value |
|---|---|---|
| `action_explored` | 빌리기 ("borrow") | **돌아가기 ("go back")** |
| `dialog_cost` | `::cost::개를` | **`::cost:: 을(를)`** |
| `strategy_desc` | 내용을 잃고 ("losing content") | **내용을 읽고 ("reading content")** |
| `dialog_requires` | `::cost::을(를) 들어야` | **`::cost:: 필요` ("needs")** |
| `add_companion` | 부대에 추가 ("add to troop") | **부대에 복귀시키기 ("return to troop")** (group: `counter_garnison`) |
| `defended_place` | 방어한 위치 ("defended location") | **탈환할 위치 ("location to retake")** |
| `gather_def_action` | 집어 들기 ("pick up") | **채집하기 ("forage")** |
| `leave_companion` | 동료 버리기 ("abandon companion") | **동료 대기시키기 ("station companion")** (group: `counter_garnison`) |
| `ambush_roaming` | 매복이다! ("it's an ambush!") | **기습! ("surprise attack!")** |
| `attack_surprise_roaming` | 매복이다! ("it's an ambush!") | **기습! ("surprise attack!")** |
| `gain_companion` | 동료와 ::value:: 관계입니다. ("the relation with companion is ::value::") | **동료와 관계 ::value::** |

### 5-2. 붐민호 whole-value application — 4 items

`trade_log_buy`, `trade_log_sell`, `cure_all_injuries`, `repair_all_armors`

> **Duplicate-id pitfall**: `add_companion`/`leave_companion` have the `id` in **2 places** in `texts_ko.xml`
> (global LMB tooltip / `counter_garnison` group). The xpath was specified **group-scoped** as `//g[@id='counter_garnison']/t[@id='…']`,
> and verification (§9) confirms the global LMB tooltip is **not contaminated**.

### 5-3. v3.2.0 addition — tavern shift-work report `gain_speciality` 1 item

Corrected 1 shift-work report notification node in the `<g id="tavern">` group. (new in v3.2.0)

| id | Current (v148) | Applied value |
|---|---|---|
| `gain_speciality` | `<b>::name::</b> 이(가) **특선 요리** `<trait>::trait::</trait>을(를) **해제**했습니다.` | `<b>::name::</b> 이(가) **특기** `<trait>::trait::</trait>을(를) **획득**했습니다.` |

- **Rationale**: EN original `unlocked the speciality <trait>` = a notification that a tavern employee **acquired a "speciality (expertise)"**.
  The Korean version mistranslated it as a dish ("특선 요리") and rendered unlock as "해제" → a **double mistranslation**.
  - In the same group, `<t id="specialities"><b>전문 분야</b></t>`, `<t id="speciality_one">특선 요리는 한 가지만 제공할 수 있습니다</t>` etc. show that "특선 요리" refers to a **dish category**, a separate term.
  - "특선 요리" (8 places in `export_ko.xml`: `CookSpecialty`, `NotifyTavern*`, `<Specialty><name>특선 요리</name></Specialty>` etc.) is **used correctly**, so it is left as-is; **only this notification node** was corrected.
- Cross-language comparison: `texts_zh.xml` "解锁了专长", and `texts_ru/pl/es/de/pt-BR` all mean "speciality open/acquire" → "특기 획득" is correct.
- **Verification**: the `gain_speciality` node contains `특기 <trait>::trait::</trait>을(를) 획득했습니다` + `특선 요리 <trait>` remaining 0 → pass.

---

## 6. Two ambiguous cases — display names confirmed by in-game observation

The 2 cases where the same token ID exists across multiple sheets so that **display-name candidates diverge and the particle decision conflicts** were deferred in the first build.
Afterward, the **actual display name was observed in-game** to confirm which sheet's name resolves them, and the display names were fixed (overridden).

| Token | Candidates (sheet) | In-game display | Handling |
|---|---|---|---|
| `[Inhalation]` | item "흡입" (batchim O) / **status "흡입제"** (batchim X) | **흡입제** | 12 places confirmed (the original particle is already 가/를 = correct → no value change) |
| `[Lucky]` | trait "행운" (batchim O) / **status "향상된 정밀도"** (batchim X) | **향상된 정밀도** | 1 place corrected `[Lucky]을 → [Lucky]를` |

```python
TOKEN_NAME_OVERRIDE = {
    "Inhalation": {"흡입제"},        # item"흡입" vs status"흡입제"
    "Lucky":      {"향상된 정밀도"},  # trait"행운" vs status"향상된 정밀도"
}
```

- Both tokens are resolved to the **status-sheet display name** (measured in-game).
- Result: **ambiguous 0** (deferral removed), patch nodes 408→409, fixes 412→413, tokens 103→104.

> Lesson: when the display name diverges due to a duplicate token ID, **in-game measurement is the only basis for confirmation** (no guessing).

---

## 7. Engine delegation — bracketed notation `이(가)/을(를)` is left untouched

The **bracketed** `이(가)`·`을(를)`·`은(는)`·`와(과)` that follow a substitution point (`::변수::`, `[Token]`, `<태그>`) is
treated as **notation the game resolves into the correct particle at runtime** and is **left as-is**. (Both v2 and v3 untouched)

- Rationale: Shiro's **official Korean (v148)** itself uses this notation extensively.
  - e.g. `::name::이(가) 죽었습니다.`, `::name1::와(과) ::name2::은(는) …`, `[FiefPlace_Throne]을(를) 건설합니다.`
- Conversely, **unbracketed particles** (`[DamageBonusPercent]이`) are not resolved by the engine and are exposed as-is → this is the **correction target** of v2/v3.
- v3's [C] also **reduces the bracketed form after `[Token]` to a single particle based on the confirmed display name** (no risk: all display-name candidates give the same decision).

> In-game check item: visually confirm that bracketed notation actually resolves into a particle (no literal `(가)`/`(를)` exposed).

---

## 8. Patch spec — JACKOB `xmlMerge`

- **Package format**: `JACKOB_WARTALES_MOD_V1` (zip root = `manifest.json` + `patches/*.json` + `README.txt`)
- **Operations**: `xmlMerge` ×2

| entry (path inside res.pak) | source | method |
|---|---|---|
| `lang/export_ko.xml` | `patches/export_ko.json` | replace node whole by sheet+id |
| `lang/texts_ko.xml` | `patches/texts_ko.json` | replace node whole by xpath (`//t[@id='…']`) |

- **Patch format**: `JACKOB_XML_PATCH_V1`
- The launcher's `xmlMerge` engine: if `xpath` exists → `SelectSingleNode(xpath)` → `ReplaceChild`;
  otherwise → `ReplaceChild` on the node whose child name is `id` within `root > sheet[@name==sheet]`. → WTMM/LauncherPatches.V030.cs

> **Pitfall 1 — markup**: `texts_ko.xml` contains Wartales-specific markup `<::color0::>…</::color0::>`.
> A standard XML parser rejects it, so the launcher must **mask, then parse, then restore** it (regex `</?::[^<>]*::>`).
> **Pitfall 2 — duplicate id**: the same node name exists per sheet (`BeltAccPushDistance`=item/skill, `MisanthropicTroop`=bonus/skill).
> `xmlMerge` only searches within the specified `sheet` scope, so other sheets are safe.

Generator: work/_make_jackob_otrans_v3.py
Artifact: mods_jackob/korean-fix.zip

---

## 9. Verification (generator-internal automatic verification)

The generator automatically verifies the following, and only writes the zip when all pass.

1. **export fragment well-formed** — 409 xml fragments parse OK
2. **texts fragment well-formed** — 16 xml fragments parse OK
3. **export replacement simulation** — replace nodes into vanilla in order → resulting document well-formed OK
   (verify **exactly 1** open/close tag per target node per sheet → blocks duplication)
4. **remaining mistranslations = 1** — `부정적 특성 한 가지를 취소할 수 있습니다` remains **only 1 case, DrinkMate (normal)**
5. **remaining particles = 0** — **re-scan** the patch output by display-name batchim; 0 missed corrections
6. **texts replacement simulation** — substitute xpath targets → after markup masking, well-formed OK
7. **texts duplicate-id target verification** — `[LMB] 주둔시키기`·`[LMB] 부대에 추가` (global tooltips) are **left as-is**, while the `counter_garnison` group nodes are **replaced**
8. **gain_speciality fix verification** — `특기 … 획득했습니다` present + `특선 요리 <trait>` remaining 0

**Execution log (summary)**

```
export patch nodes: 409 (particle-fixed nodes: 359)
particle fixes total: 413 across 104 tokens
texts patch nodes: 16
wrote 한국어오역수정_v3.zip 30141 bytes
export/texts xml fragments well-formed: OK (409/16 nodes)
patched export_ko.xml well-formed: OK
bonus 오역 잔존: 없음 (DrinkMate 정상 1건만 유지)
조사 잔존 오류: 0 (모든 토큰 조사 확정)
patched texts_ko.xml well-formed: OK · texts 중복 id 대상 검증: OK
gain_speciality(특선 요리) 오역 교정 검증: OK
표시명 후보 불일치(보류): (없음)
```

**In-game result**: after applying v3, **confirmed working** (user, 2026-12-02). 7.png (`받은 피해가`)·8.png (`치명타를`) corrections confirmed.

---

## 10. Apply / rollback

### Required premise — WTMM markup-masking regex fix
Since v3 touches `texts_ko.xml`, a launcher whose **masking regex is `</?::[^<>]*::>` (both opening/closing tags)** is required.
An older version whose masking regex handled **only the opening tag** (`<::[^<>]*::>`) left the closing `</::color0::>`, and
`XmlDocument.LoadXml` failed with `a name cannot start with the ':' character`. Fix location: WTMM/LauncherPatches.V030.cs

### Apply
- **Live (in-game) folder**: `WTMM` / **build space**: a separate `WTMM` copy
  - ⚠️ On rebuild, the exe must be updated in **both** locations to take effect in-game.
- Launch WTMM → check `한국어오역수정 v3` → **[Apply changes]** → launch the game.
- If v2/`v1.2.0` is installed, first **Off/Uninstall** it, then apply v3.
- If updated with the same filename and version, you must toggle **Off → On once** to re-apply.

### In-game check items
- 7.png: 외로운 늑대 ("Lone Wolf") — `받은 피해가` (particle `가`)
- 8.png: 민첩 ("Nimble") — `치명타를` (particle `를`)
- `[Inhalation]` → 흡입제가/흡입제를 · `[Lucky]` → 향상된 정밀도를
- Tavern shift-work report — `특기 … 획득했습니다` (not 특선 요리)
- Whether bracketed notation (`::name::이(가)` etc.) appears **resolved into a particle** in-game (no literal exposure)
- **Status: confirmed working** (2026-12-02) / global particle visual comparison in progress

### Rollback
- Turn the mod **Off** or **Uninstall** in WTMM → restores vanilla `export_ko.xml`·`texts_ko.xml` (original res.pak preserved).

---

## 11. Changelog

> New changes are appended at the **bottom** of this list in ascending date order (oldest → newest).
> (Do not insert change blocks at the top of the document.)

### v1.0.0 (2026-11-24) — initial

*Written: 2026-11-24 — identified the cause (TM contamination) of the 6 Korean mistranslations of the "removes a negative trait" lines + KO/EN/FR three-way comparison + produced and verified a JACKOB xmlMerge patch. Includes translation of 1 untranslated unique description of `BeltAccPushDistance` (등 받침대).*

### v1.2.0 (2026-12-01) — prison-wine description clarification added

*Updated: 2026-12-01 — translated and added 1 untranslated unique description of the item-sheet "등 받침대", and merged·renamed it into the existing mistranslation-fix mod (`한국어오역수정`, id `local.ko-fix`). Added the skill-sheet "감옥 포도주" (`S_Captured_7_2`) description clarification (v1.2.0; since the original was a mess, this is **not a mistranslation fix but a code-based Korean polish**). **In-game check: working** (등 받침대 description shown in Korean + 감옥 포도주 description shown correctly).*

### v2.0.0 (2026-12-02) — 붐민호 selection + global particles (이/가) comprehensive

*Written: 2026-12-02 — re-judged the 붐민호 (BOOM) patch against the EN original and produced·verified the **v2 comprehensive edition** (`local.ko-fix2`) bundling v1.2.0 (8) + new individual fixes (43) + global particle correction (160 nodes) + texts UI (15). Also fixed the WTMM markup-masking regex bug (closing tag not handled).*

### v3.0.0 (2026-12-02) — v3 comprehensive edition (auto-mapping full rewrite)

*Written: 2026-12-02 — the **v3 comprehensive edition** (`legbreaker.ko-fix3`) that fully rewrote v2's hardcoded particle correction into **token→display-name auto-mapping**. Corrected **413 places / 104 tokens** of particles, including 7.png (`받은 피해이`)·8.png (`치명타을`), and verified 0 remaining particles. `Inhalation`/`Lucky` display names confirmed by in-game observation (0 deferred). For the detailed procedure see Documents/작업일지.md §13-67.*

### v3.1.0 (2026-12-05) — Belerion figurehead·Hector quest corrections (5 nodes total)

| # | Sheet/node | Before | After | Rationale |
|---|---|---|---|---|
| 1 | item/`Siren` | 강철 세이렌 ("steel siren") | **강철 세이렌 선수상** ("steel siren figurehead") | figurehead suffix unification |
| 2 | item/`SirenT2` | 아케드 강철 세이렌 ("Akad steel siren") | **아케드 강철 세이렌 선수상** ("Akad steel siren figurehead") | 〃 (upgrade) |
| 3 | item/`Ram` | 강철 양 ("steel ram") | **강철 양 선수상** ("steel ram figurehead") | 〃 |
| 4 | item/`RamT2` | 아케드 강철 양 ("Akad steel ram") | **아케드 강철 양 선수상** ("Akad steel ram figurehead") | 〃 (upgrade) |
| 5 | element/`B1CastleHaliosHector` | (requirement text) 아케드 강철 **공성망치** ("Akad steel siege hammer") | 아케드 강철 **양 선수상** ("Akad steel ram figurehead") | Hector quest mistranslation |

- **Suffix-unification rationale**: `SunGod`/`SunGodT2`, which belong to the same `FigureHead` family, include "선수상" ("figurehead") as `강철 헥수라 선수상`/`아케드 강철 헥수라 선수상`. While the Siren and Ram had no suffix even in the original text (French) — confirmed by comparison of 9 languages — for UI consistency the user directed that a **suffix be attached identical to Hexura (헥수라)**.
- **Quest-mistranslation rationale**: In `export_ko.xml`, the `B1CastleHaliosHector` requirement text wrongly labeled the actual item (`RamT2` = 아케드 강철 양) as "공성망치". The translator appears to have confused it with the separate siege weapon `BatteringRam` ("공성 망치"), and it is a **notational error, not a logic bug**. Since the item name changed to "…양 선수상", the requirement text was matched to the same string.
- **Transcreation of the Ram figurehead description**: Carries into Korean the wordplay of the original `Bélier` (French)/`Ram` (English) (ram [male sheep] ↔ ramming beakhead / siege ram) and the jab "vulgar/obscene." Since Korean uses different words for "양" and "공성추", the homonym cannot be preserved; instead, the fact that the **slang "박다" (① to ram hard ② to have sex) overlaps with the two meanings of the English `ram`** was used to carry over the vulgar humor layer.
  - Before: `오랫동안, 가식적이고 현학적인 자들은 이 선수상이 '음란'하다고 주장하며 비웃었습니다.`
  - After: `양은 원래 머리로 '박는' 짐승입니다. 이 선수상도 예외가 아니라서, 앞에 오는 배마다 뿔로 마구 '박아'버립니다. 그래서일까요? 가식적인 자들은 이 선수상이 '음란하다'고 수군거렸습니다.`
- Verification: the 5 items above present + new Ram description present + 0 remaining `아케드 강철 공성망치`/old description + 0 remaining particles → **all pass**.

### v3.2.0 (2026-12-06) — Tavern shift-work report mistranslation fix (1 texts node)

Reflected the 1 mistranslation of the tavern (Tavern) shift-work report notification `gain_speciality`.

| Sheet/node | Before | After |
|---|---|---|
| texts/`gain_speciality` | `특선 요리 <trait>::trait::</trait>을(를) **해제**했습니다` | `특기 <trait>::trait::</trait>을(를) **획득**했습니다` |

- **Rationale**: EN original `unlocked the speciality <trait>` = a notification that a tavern employee **acquired a "speciality (expertise)"**. The Korean version mistranslated it as a dish ("특선 요리") and rendered unlock as "해제" → a **double mistranslation**. "특선 요리" (a dish category) is a separate term used correctly in 8 places in `export_ko.xml`, so it is left as-is, and **only this notification node** was corrected.
- Verification: `특기 … 획득했습니다` present + `특선 요리 <trait>` remaining 0 → **pass**. (texts nodes 15 → **16**)
