# Korean Translation Fix v3

**English** · [한국어](README.ko.md)

A Korean translation patch that auto-corrects particle markers (이/가, 을/를, 은/는, 과/와) and fixes mistranslations.

## Installation / Download

1. Download the latest `한국어오역수정_v3.zip` from this repository's **Releases**.
2. Launch **WTMM** (Wartales Mod Manager) and put the zip into the game folder's `mods` (drag and drop onto the window also works).
3. Check this mod in the list and press **Deploy**.
4. To revert, turn this mod Off in WTMM or delete (Uninstall) it.

> Environment: **WTMM launcher** · **Wartales v1.0.48274** · mod package `한국어오역수정_v3.zip` (v3.1.0, id `legbreaker.ko-fix3`)

---

> Target game: **Wartales** (Shiro Games), v1.0.48274 (P2P)
> Install path: `C:\Games\Wartales.v1.0.48274-P2P`
> Targets: **`lang/export_ko.xml`** + **`lang/texts_ko.xml`** inside `res.pak`
>   - `export_ko.xml`: replace whole sheet+id nodes — **414 nodes total** (of which **359** are particle-fix nodes)
>   - `texts_ko.xml`: replace whole `//t[@id]` xpath nodes — **15 nodes total**
> Written: 2026-12-02 (v3.1.0 updated 2026-12-05) / Artifact: 한국어오역수정_v3.zip (v3.1.0, id `legbreaker.ko-fix3`, author `legbreaker`, 29,744 bytes)
> Generator: work/_make_jackob_otrans_v3.py
> Predecessor docs: 한국어오역수정_v2.md · 한국어오역수정.md
> Related work log: 작업일지.md §13-67 (session 63)

This document is the production record of the **v3 mod** (`legbreaker.ko-fix3`), which **succeeds (and includes) v2** (`legbreaker.ko-fix2`) and **fully rewrites global particle correction from "4 hardcoded patterns" to "token → display-name auto-mapping + batchim computation."**

Only verified and confirmed facts are stated.

---

## 0. Summary (TL;DR)

| Item | Content |
|---|---|
| Fix scope | `export_ko.xml` **414 nodes** (particle fixes 359 + v3.1.0 figureheads/quest 5) + `texts_ko.xml` **15 nodes** |
| [A] v1.2.0 kept | **8 items** — item/등 받침대 ("back rest"), bonus (6 mistranslations), skill/감옥 포도주 ("prison wine") |
| [B] new individual fixes | **48 items** — 붐민호 (Boom-min-ho) selection (41 individual replacements + 2 whole) + v3.1.0 figurehead suffixes 4 + Hector requirement text 1. Succeeded from v2 |
| **[C] global particle correction** | **413 places / 104 tokens** — `이/가`·`을/를`·`은/는`·`과/와` + literal `이(가)/을(를)` after tokens |
| [D] texts_ko.xml | **15 items** — UI strings 11 + 붐민호 whole 4. Succeeded from v2 |
| Key points vs v2 | ① abandon hardcoding → **auto-mapping** (blocks recurring omissions) ② extend to **을/를·은/는·과/와** ③ include the v2-omitted token (`DamageReducePercent`) and objective case (`CritHitPercent]을`) |
| 7.png fix | `[DamageReducePercent]이` → **`[DamageReducePercent]가`** (received damage-ga) |
| 8.png fix | `[CritHitPercent]을` → **`[CritHitPercent]를`** (critical hit-reul) |
| ambiguous | **0** — `[Inhalation]`/`[Lucky]` display names confirmed by in-game observation (§5) |
| Patch method | WTMM **`xmlMerge`** (`JACKOB_XML_PATCH_V1`) — export by sheet+id, texts by xpath |
| Verification | fragment well-formed + replacement simulation + remaining mistranslations (1 normal DrinkMate) + **0 remaining particles** + texts duplicate-id target check → **all pass** |
| In-game check | **confirmed working** (user, 2026-12-02) |
| Rollback | Turn mod Off / Uninstall in WTMM → restore vanilla |
| Premise (important) | Since it touches `texts_ko.xml`, a **WTMM markup-masking regex fix is required** (same as v2 §9) |

Key line:
> If v2 caught particles **only partially** with "4 hardcoded patterns," v3 is a **deterministic auto-correction** that **reads a token's display name and computes the particle from its batchim**.
> That is why it catches everything without omission — from "tokens sharing the same display name being missed" (`DamageReducePercent`) to "a different particle family" (`을/를`).

### 0-1. v3.1.0 additional changes (2026-12-05)

Reflects 2 items found while testing 벨레리온(Belerion). (5 nodes total)

| # | Sheet/node | Before | After | Rationale |
|---|---|---|---|---|
| 1 | item/`Siren` | 강철 세이렌 ("steel siren") | **강철 세이렌 선수상** ("steel siren figurehead") | figurehead suffix unification |
| 2 | item/`SirenT2` | 아케드 강철 세이렌 ("Akad steel siren") | **아케드 강철 세이렌 선수상** ("Akad steel siren figurehead") | 〃 (upgrade) |
| 3 | item/`Ram` | 강철 양 ("steel ram") | **강철 양 선수상** ("steel ram figurehead") | 〃 |
| 4 | item/`RamT2` | 아케드 강철 양 ("Akad steel ram") | **아케드 강철 양 선수상** ("Akad steel ram figurehead") | 〃 (upgrade) |
| 5 | element/`B1CastleHaliosHector` | (requirement text) 아케드 강철 **공성망치** ("Akad steel siege hammer") | 아케드 강철 **양 선수상** ("Akad steel ram figurehead") | Hector quest mistranslation |

- **Suffix-unification rationale**: `SunGod`/`SunGodT2`, which belong to the same `FigureHead` family, include "선수상" ("figurehead") as `강철 헥수라 선수상`/`아케드 강철 헥수라 선수상`. While the Siren and Ram had no suffix even in the original text (French) — confirmed by comparison of 9 languages — for UI consistency the user directed that a **suffix be attached identical to Hexura (헥수라)**.
- **Quest-mistranslation rationale**: In export_ko.xml, the `B1CastleHaliosHector` requirement text wrongly labeled the actual item (`RamT2` = 아케드 강철 양) as "공성망치". The translator appears to have confused it with the separate siege weapon `BatteringRam` ("공성 망치"), and it is a **notational error, not a logic bug**. Since the item name changed to "…양 선수상", the requirement text was matched to the same string.
- **Transcreation of the Ram figurehead description**: Carries into Korean the wordplay of the original `Bélier` (French)/`Ram` (English) (ram [male sheep] ↔ ramming beakhead / siege ram) and the jab "vulgar/obscene." Since Korean uses different words for "양" and "공성추", the homonym cannot be preserved; instead, the fact that the **slang "박다" (① to ram hard ② to have sex) overlaps with the two meanings of the English `ram`** was used to carry over the vulgar humor layer.
  - Before: `오랫동안, 가식적이고 현학적인 자들은 이 선수상이 '음란'하다고 주장하며 비웃었습니다.`
  - After: `양은 원래 머리로 '박는' 짐승입니다. 이 선수상도 예외가 아니라서, 앞에 오는 배마다 뿔로 마구 '박아'버립니다. 그래서일까요? 가식적인 자들은 이 선수상이 '음란하다'고 수군거렸습니다.`
- Verification: the 5 items above present + new Ram description present + 0 remaining `아케드 강철 공성망치`/old description + 0 remaining particles → **all pass**.

---

## 1. Background — v2 → v3

- **v2** (`legbreaker.ko-fix2`) was a comprehensive edition bundling v1.2.0 (8) + 붐민호 selection (43) + **global particle (이/가) correction** + texts UI (15).
  → 한국어오역수정_v2.md
- However, v2's global particle correction **hardcoded 4 patterns into code**, and two limitations surfaced in in-game testing:
  - **7.png — `받은 피해이`**: `[DamageReducePercent]` was **omitted** from v2's patterns (only `DamageTakenPercent`, with the same "받은 피해" display name, existed).
  - **8.png — `치명타을`**: v2 handled **only the subjective case 이/가**, and the objective case `을/를` was **out of scope from the start**.
- → Redesigning so that the particle is **determined not by token ID but by the batchim of the display name** is **v3**.
  Because it automatically reads and computes the display name, **pattern omissions and family omissions disappear at the root.**

> ⚠️ It touches the **same files (export_ko.xml·texts_ko.xml)** as v2 (`legbreaker.ko-fix2`)/v1.2.0 (`legbreaker.ko-fix`), so **do not apply simultaneously**.
> If an earlier version is installed, first Off/Uninstall it, then apply v3.

---

## 2. Correction principle — token → display-name auto-mapping

In Wartales body text, `[TokenName]` is replaced by the game at runtime with that node's **display name (`<name>`)**.
Therefore the particle attached after a token is deterministically decided by **whether the display name's last syllable has a batchim**.

| Batchim | 이/가 | 을/를 | 은/는 | 과/와 |
|---|---|---|---|---|
| **present** | 이 | 을 | 은 | 과 |
| **absent** | 가 | 를 | 는 | 와 |

- **Display-name map construction**: v3 builds `token_names[nodeID] = {<name> display names}` from the vanilla+[A]+[B] result (**4,558 entries**).
- **Decision**: compute the particle from `last_hangul` (last Hangul syllable) + `has_batchim` (`(ord−0xAC00) % 28 ≠ 0`).
- **Matching regex**: `\[([A-Za-z_]\w*)\](이\(가\)|을\(를\)|이|가|을|를|은|는|과|와)(?![가-힣])`
- **Deferred (ambiguous)**: when the same token ID exists across multiple sheets, display-name candidates diverge, and **the particle decision conflicts**, it is not replaced (to prevent wrong correction). → **0 cases** in v3 (resolved in §5).
- **Unresolved tokens**: pseudo-tokens without `<name>` (`DMG`·`XX`·`LMB`, etc.) cannot be decided → auto-skipped.
- **patch node**: collect **only nodes that differ** from vanilla (particle fixes + [A]/[B] individual fixes).

> Why is "listing patterns" as in v2 dangerous: there are **2** tokens whose display name is "받은 피해" (`DamageReducePercent`·`DamageTakenPercent`), but v2 listed only 1 and missed half. **Automatic computation by display name** structurally has no such pitfall.

---

## 3. `export_ko.xml` modifications

### 3-1. [A] v1.2.0 kept — 8 items

The 8 items of v1.2.0 are **included as-is**. (For detailed rationale see 한국어오역수정.md §3·§6·§7)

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

### 3-2. [B] new individual fixes — 43 items (붐민호 selection, succeeded from v2)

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

### 3-3. [C] global particle auto-correction — 413 places / 104 tokens (359 nodes)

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

## 4. `texts_ko.xml` modifications — [D] 15 items (succeeded from v2)

`texts_ko.xml` has a `<t id="…">` structure, so it uses **xpath (`//t[@id='…']`) to replace the node whole**.

### 4-1. Individual replacements — 11 items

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

### 4-2. 붐민호 whole-value application — 4 items

`trade_log_buy`, `trade_log_sell`, `cure_all_injuries`, `repair_all_armors`

> **Duplicate-id pitfall**: `add_companion`/`leave_companion` have the `id` in **2 places** in `texts_ko.xml`
> (global LMB tooltip / `counter_garnison` group). The xpath was specified **group-scoped** as `//g[@id='counter_garnison']/t[@id='…']`,
> and verification (§8) confirms the global LMB tooltip is **not contaminated**.

---

## 5. Two ambiguous cases — display names confirmed by in-game observation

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

## 6. Engine delegation — bracketed notation `이(가)/을(를)` is left untouched

The **bracketed** `이(가)`·`을(를)`·`은(는)`·`와(과)` that follow a substitution point (`::변수::`, `[Token]`, `<태그>`) is
treated as **notation the game resolves into the correct particle at runtime** and is **left as-is**. (Both v2 and v3 untouched)

- Rationale: Shiro's **official Korean (v148)** itself uses this notation extensively.
  - e.g. `::name::이(가) 죽었습니다.`, `::name1::와(과) ::name2::은(는) …`, `[FiefPlace_Throne]을(를) 건설합니다.`
- Conversely, **unbracketed particles** (`[DamageBonusPercent]이`) are not resolved by the engine and are exposed as-is → this is the **correction target** of v2/v3.
- v3's [C] also **reduces the bracketed form after `[Token]` to a single particle based on the confirmed display name** (no risk: all display-name candidates give the same decision).

> In-game check item: visually confirm that bracketed notation actually resolves into a particle (no literal `(가)`/`(를)` exposed).

---

## 7. Patch spec — WTMM `xmlMerge`

- **Package format**: `JACKOB_WARTALES_MOD_V1` (zip root = `manifest.json` + `patches/*.json` + `README.txt`)
- **Operations**: `xmlMerge` ×2

| entry (path inside res.pak) | source | method |
|---|---|---|
| `lang/export_ko.xml` | `patches/export_ko.json` | replace node whole by sheet+id |
| `lang/texts_ko.xml` | `patches/texts_ko.json` | replace node whole by xpath (`//t[@id='…']`) |

- **Patch format**: `JACKOB_XML_PATCH_V1`
- WTMM's `xmlMerge` engine: if `xpath` exists → `SelectSingleNode(xpath)` → `ReplaceChild`;
  otherwise → `ReplaceChild` on the node whose child name is `id` within `root > sheet[@name==sheet]`. → LauncherPatches.V030.cs

> **Pitfall 1 — markup**: `texts_ko.xml` contains Wartales-specific markup `<::color0::>…</::color0::>`.
> A standard XML parser rejects it, so WTMM must **mask, then parse, then restore** it (regex `</?::[^<>]*::>`).
> **Pitfall 2 — duplicate id**: The same node name exists per sheet. `xmlMerge` only searches within the specified `sheet` scope, so other sheets are safe.

Generator: work/_make_jackob_otrans_v3.py
Artifact: mods_jackob/한국어오역수정_v3.zip

---

## 8. Verification (generator-internal automatic verification)

The generator automatically verifies the following, and only writes the zip when all pass.

1. **export fragment well-formed** — 409 xml fragments parse OK
2. **texts fragment well-formed** — 15 xml fragments parse OK
3. **export replacement simulation** — replace nodes into vanilla in order → resulting document well-formed OK
   (verify **exactly 1** open/close tag per target node per sheet → blocks duplication)
4. **remaining mistranslations = 1** — `부정적 특성 한 가지를 취소할 수 있습니다` remains **only 1 case, DrinkMate (normal)**
5. **remaining particles = 0** — **re-scan** the patch output by display-name batchim; 0 missed corrections
6. **texts replacement simulation** — substitute xpath targets → after markup masking, well-formed OK
7. **texts duplicate-id target verification** — `[LMB] 주둔시키기`·`[LMB] 부대에 추가` (global tooltips) are **left as-is**, while the `counter_garnison` group nodes are **replaced**

**Execution log (summary)**

```
export patch nodes: 409 (particle-fixed nodes: 359)
particle fixes total: 413 across 104 tokens
texts patch nodes: 15
wrote 한국어오역수정_v3.zip 28342 bytes
export/texts xml fragments well-formed: OK (409/15 nodes)
patched export_ko.xml well-formed: OK
bonus 오역 잔존: 없음 (DrinkMate 정상 1건만 유지)
조사 잔존 오류: 0 (모든 토큰 조사 확정)
patched texts_ko.xml well-formed: OK · texts 중복 id 대상 검증: OK
표시명 후보 불일치(보류): (없음)
```

**In-game result**: after applying v3, **confirmed working** (user, 2026-12-02). 7.png (`받은 피해가`)·8.png (`치명타를`) corrections confirmed.

---

## 9. Apply / rollback

### Required premise — WTMM markup-masking regex fix
Since v3 touches `texts_ko.xml`, a WTMM whose **masking regex is `</?::[^<>]*::>` (both opening/closing tags)** is required. (See v2 §9)

### Apply
- **Live (in-game) folder**: `C:\Games\WTMM` / **build space**: `C:\k8\WTMM`
  - ⚠️ On rebuild, the exe must be updated in **both** locations to take effect in-game.
- Launch WTMM → check `한국어오역수정 v3` → **[Apply changes]** → launch the game.
- If v2/`v1.2.0` is installed, first **Off/Uninstall** it, then apply v3.
- If updated with the same filename and version, you must toggle **Off → On once** to re-apply.

### In-game check items
- 7.png: 외로운 늑대 ("Lone Wolf") — `받은 피해가` (particle `가`)
- 8.png: 민첩 ("Nimble") — `치명타를` (particle `를`)
- `[Inhalation]` → 흡입제가/흡입제를 · `[Lucky]` → 향상된 정밀도를
- Whether bracketed notation (`::name::이(가)` etc.) appears **resolved into a particle** in-game (no literal exposure)
- **Status: confirmed working** (2026-12-02) / global particle visual comparison in progress

### Rollback
- Turn the mod **Off** or **Uninstall** in WTMM → restores vanilla `export_ko.xml`·`texts_ko.xml` (original res.pak preserved).

---

*Written: 2026-12-02 — a **v3 comprehensive edition** (`legbreaker.ko-fix3`) that fully rewrote v2's hardcoded particle correction into **token→display-name auto-mapping**. Corrected **413 places / 104 tokens** of particles, including 7.png (`받은 피해이`)·8.png (`치명타을`), and verified 0 remaining particles. `Inhalation`/`Lucky` display names confirmed by in-game observation (0 deferred). For detailed procedure see 작업일지.md §13-67.*
