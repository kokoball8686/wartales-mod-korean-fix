# 한국어 번역 수정 v3

[English](README.md) · **한국어**

전역 조사(이/가·을/를·은/는·과/와)를 자동 교정하는 한국어 번역 패치.

## 설치 / 다운로드

1. 이 저장소의 **Releases** 에서 최신 `한국어오역수정_v3.zip` 을 내려받는다.
2. **WTMM**(Wartales Mod Manager)을 실행하고, 게임 폴더의 `mods` 에 zip 을 넣는다(창에 드래그 앤 드롭도 가능).
3. 목록에서 이 모드를 체크하고 **Deploy** 를 누른다.
4. 되돌리려면 WTMM에서 이 모드를 Off 하거나 삭제(Uninstall)한다.

> 환경: **WTMM 런처** · **Wartales v1.0.48274** · 모드 패키지 `한국어오역수정_v3.zip` (v3.1.0, id `legbreaker.ko-fix3`)

---

> 대상 게임: **Wartales** (Shiro Games), v1.0.48274 (P2P)
> 설치 경로: `C:\Games\Wartales.v1.0.48274-P2P`
> 수정 대상: `res.pak` 내 **`lang/export_ko.xml`** + **`lang/texts_ko.xml`**
>   - `export_ko.xml`: 시트+id 노드 통째 교체 — **총 414개 노드** (이 중 **359개**가 조사 교정 노드)
>   - `texts_ko.xml`: `//t[@id]` xpath 노드 통째 교체 — **총 15개 노드**
> 작성일: 2026-12-02 (v3.1.0 갱신 2026-12-05) / 산출물: 한국어오역수정_v3.zip (v3.1.0, id `legbreaker.ko-fix3`, author `legbreaker`, 29,744 bytes)
> 생성기: work/_make_jackob_otrans_v3.py
> 전작 문서: 한국어오역수정_v2.md · 한국어오역수정.md
> 관련 작업일지: 작업일지.md §13-67 (63차 세션)

본 문서는 **v2**(`legbreaker.ko-fix2`)를 승계(포함)하면서, 전역 조사 교정을
**"패턴 4개 하드코딩"에서 "토큰 → 표시명 자동 매핑 + 받침 계산"으로 전면 재작성**한
**v3 모드**(`legbreaker.ko-fix3`)의 제작 기록이다.

확인·검증된 사실만 서술한다.

---

## 0. 요약 (TL;DR)

| 항목 | 내용 |
|---|---|
| 수정 범위 | `export_ko.xml` **414 노드**(조사 교정 359 + v3.1.0 선수상/퀘스트 5) + `texts_ko.xml` **15 노드** |
| [A] v1.2.0 유지 | **8건** — item/등 받침대, bonus(오역 6), skill/감옥 포도주 |
| [B] 신규 개별 교정 | **48건** — 붐민호 선별(개별 치환 41 + 통째 2) + v3.1.0 선수상 접미어 4 + 헥터 요구문구 1. v2 승계 |
| **[C] 전역 조사 교정** | **413곳 / 104 토큰** — `이/가`·`을/를`·`은/는`·`과/와` + 토큰 뒤 리터럴 `이(가)/을(를)` |
| [D] texts_ko.xml | **15건** — UI 문자열 11 + 붐민호 통째 4. v2 승계 |
| v2 대비 핵심 | ① 하드코딩 폐기 → **자동 매핑**(누락 재발 차단) ② **을/를·은/는·과/와**까지 확장 ③ v2 누락 토큰(`DamageReducePercent`)·목적격(`CritHitPercent]을`) 포함 |
| 7.png 교정 | `[DamageReducePercent]이` → **`[DamageReducePercent]가`** (받은 피해가) |
| 8.png 교정 | `[CritHitPercent]을` → **`[CritHitPercent]를`** (치명타를) |
| ambiguous | **0** — `[Inhalation]`/`[Lucky]`는 인게임 관찰로 표시명 확정(§5) |
| 패치 방법 | WTMM **`xmlMerge`** (`JACKOB_XML_PATCH_V1`) — export는 시트+id, texts는 xpath |
| 검증 | 조각 well-formed + 교체 시뮬레이션 + 오역 잔존(정상 DrinkMate 1건) + **조사 잔존 0** + texts 중복 id 대상 확인 → **전부 통과** |
| 인게임 확인 | **정상 동작 확인**(사용자, 2026-12-02) |
| 롤백 | WTMM에서 모드 Off / Uninstall → vanilla 복원 |
| 전제(중요) | `texts_ko.xml`을 건드리므로 **WTMM 마크업 마스킹 정규식 수정 필요**(v2 §9와 동일) |

핵심 한 줄:
> v2가 "하드코딩한 4개 패턴"으로 조사를 **일부만** 잡았다면, v3는 **토큰의 표시명을 읽어 받침으로 조사를 계산**하는
> **결정론적 자동 교정**이다. 그래서 "같은 표시명을 쓰는 토큰 누락"(`DamageReducePercent`)·"다른 조사 계열"(`을/를`)까지
> 빠짐없이 잡는다.

### 0-1. v3.1.0 추가 변경 (2026-12-05)

벨레리온(Belerion) 테스트 중 발견한 2건을 반영했다. (총 5개 노드)

| # | 시트/노드 | 변경 전 | 변경 후 | 근거 |
|---|---|---|---|---|
| 1 | item/`Siren` | 강철 세이렌 | **강철 세이렌 선수상** | 선수상 접미어 통일 |
| 2 | item/`SirenT2` | 아케드 강철 세이렌 | **아케드 강철 세이렌 선수상** | 〃 (업그레이드) |
| 3 | item/`Ram` | 강철 양 | **강철 양 선수상** | 〃 |
| 4 | item/`RamT2` | 아케드 강철 양 | **아케드 강철 양 선수상** | 〃 (업그레이드) |
| 5 | element/`B1CastleHaliosHector` | (요구문구) 아케드 강철 **공성망치** | 아케드 강철 **양 선수상** | 헥터 퀘스트 오역 |

- **접미어 통일 근거**: 같은 `FigureHead` 계열인 `SunGod`/`SunGodT2`가 `강철 헥수라 선수상`/
  `아케드 강철 헥수라 선수상`으로 "선수상"을 포함한다. 세이렌·양은 원문(프랑스어)부터 접미어가
  없으나(9개 언어 대조로 확인), UI 표기 일관성을 위해 사용자 지시로 **헥수라와 동일하게 접미어를 부착**한다.
- **퀘스트 오역 근거**: export_ko.xml 의
  `B1CastleHaliosHector` 요구문구가 실제 아이템(`RamT2` = 아케드 강철 양)을 "공성망치"로 잘못 표기했다.
  번역가가 별개 공성 병기 `BatteringRam`("공성 망치")과 혼동한 것으로 보이며, **로직 버그가 아니라 표기 오류**다.
  아이템명이 "…양 선수상"으로 바뀌므로 요구문구도 동일 문자열로 맞췄다.
- **양 선수상 설명문 초월번역**: 원문 `Bélier`(프랑스어)/`Ram`(영어)의 언어유희
  (숫양 ↔ 들이받는 충각·공성추)와 "저속하다/음란하다"는 비꼼을 한국어로 이식.
  한국어는 "양"과 "공성추"가 다른 단어라 동음이의는 살릴 수 없으므로,
  **속어 "박다"(① 세게 들이받다 ② 성교하다)가 영어 `ram`의 두 뜻과 겹치는 점**을 활용해
  저속 유머층을 옮겼다.
  - 변경 전: `오랫동안, 가식적이고 현학적인 자들은 이 선수상이 '음란'하다고 주장하며 비웃었습니다.`
  - 변경 후: `양은 원래 머리로 '박는' 짐승입니다. 이 선수상도 예외가 아니라서, 앞에 오는 배마다 뿔로 마구 '박아'버립니다. 그래서일까요? 가식적인 자들은 이 선수상이 '음란하다'고 수군거렸습니다.`
- 검증: 위 5건 존재 + Ram 설명문 신규 존재 + `아케드 강철 공성망치`/구 설명문 잔존 0 + 조사 잔존 0 → **전부 통과**.

---

## 1. 배경 — v2 → v3

- **v2**(`legbreaker.ko-fix2`)는 v1.2.0(8건) + 붐민호 선별(43) + **전역 조사(이/가) 교정** + texts UI(15)를 묶은 총망라판이었다.
  → 한국어오역수정_v2.md
- 그러나 v2의 전역 조사는 **패턴 4개를 코드에 하드코딩**한 방식이었고, 인게임 테스트에서 두 한계가 드러났다:
  - **7.png — `받은 피해이`**: `[DamageReducePercent]`가 v2 패턴에서 **누락**(같은 "받은 피해" 표시명인 `DamageTakenPercent`만 있었음).
  - **8.png — `치명타을`**: v2는 **주격 이/가만** 다뤘고, 목적격 `을/를`은 **애초에 범위 밖**이었다.
- → 조사를 **토큰ID가 아니라 "표시명의 받침"으로 결정**하는 방식으로 재설계한 것이 **v3**다.
  표시명을 자동으로 읽어 계산하므로 **패턴 누락·계열 누락이 원천적으로 사라진다.**

> ⚠️ v2(`legbreaker.ko-fix2`)/v1.2.0(`legbreaker.ko-fix`)과 **같은 파일(export_ko.xml·texts_ko.xml)을 건드리므로 동시 적용 금지**.
> 이전 버전이 설치돼 있으면 먼저 Off/Uninstall 후 v3를 적용한다.

---

## 2. 교정 원리 — 토큰 → 표시명 자동 매핑

워테일즈 본문에서 `[TokenName]` 은 게임이 런타임에 그 노드의 **표시명(`<name>`)** 으로 치환한다.
따라서 토큰 뒤에 붙는 조사는 **표시명 마지막 음절의 받침 유무**로 결정론적으로 정해진다.

| 받침 | 이/가 | 을/를 | 은/는 | 과/와 |
|---|---|---|---|---|
| **있음** | 이 | 을 | 은 | 과 |
| **없음** | 가 | 를 | 는 | 와 |

- **표시명 맵 구축**: v3는 바닐라+[A]+[B] 결과에서 `token_names[노드ID] = {<name> 표시명들}` 을 만든다(**4,558개**).
- **판정**: `last_hangul`(마지막 한글 음절) + `has_batchim`(`(ord−0xAC00) % 28 ≠ 0`) 로 조사를 계산한다.
- **매칭 정규식**: `\[([A-Za-z_]\w*)\](이\(가\)|을\(를\)|이|가|을|를|은|는|과|와)(?![가-힣])`
- **보류(ambiguous)**: 같은 토큰ID가 여러 시트에 있어 표시명 후보가 갈리고 **조사 판정이 엇갈리면** 치환하지 않는다(오교정 방지). → v3에서는 **0건**(§5에서 해소).
- **미해석 토큰**: `<name>` 이 없는 의사 토큰(`DMG`·`XX`·`LMB` 등)은 판정 불가 → 자동 스킵.
- **patch 노드**: 바닐라 대비 **달라진 노드만** 수집(조사 교정 + [A]/[B] 개별 교정).

> 왜 v2처럼 "패턴 나열"이 위험한가: 표시명이 "받은 피해"인 토큰이 **2개**(`DamageReducePercent`·`DamageTakenPercent`)인데
> v2는 1개만 나열해 절반을 놓쳤다. **표시명 기준 자동 계산**은 이 함정이 구조적으로 없다.

---

## 3. `export_ko.xml` 수정 내역

### 3-1. [A] v1.2.0 유지 — 8건

v1.2.0의 8건을 **그대로 포함**한다. (상세 근거는 한국어오역수정.md §3·§6·§7)

| 시트 | id | 내용 |
|---|---|---|
| item | `BeltAccPushDistance` | 등 받침대 고유 설명 **미번역(영어)** → 한국어 번역 추가 |
| bonus | `MisanthropicTroop` | "부정적 특성 취소"(오역) → "반사회적 인격장애자 특성 획득" |
| bonus | `FirecampUpgrade2_Influence` | 오역 → "영향력을 ::value::씩 획득합니다." |
| bonus | `InfluenceGainAssassinationMission` | 오역 → "영향력도 ::value:: 생성됩니다." |
| bonus | `InfluenceGainTradeGoods` | 〃 |
| bonus | `InfluenceGainPrisonnersGiven` | 〃 |
| bonus | `InfluenceGainRatNest` | 〃 |
| skill | `S_Captured_7_2` | 감옥 포도주 설명 명확화(코드 동작 기준) |

### 3-2. [B] 신규 개별 교정 — 43건 (붐민호 선별, v2 승계)

v2와 **동일**. 노드 블록 안에서 `찾을문자열 → 바꿀문자열` 치환 후 **노드 통째 교체**한다.

| 시트 | id | 현행(v148) | 적용값 |
|---|---|---|---|
| unitClass | `Thaumaturge` | 마술사 | **비술사** |
| attribute | `Health` | 체력 | **생명력** |
| attribute | `MaxHealth` | 체력 | **최대 생명력** |
| attribute | `Constitution` | 기질 | **건강** |
| notify | `NotifyTraitUnlock` | 특성을 해제 | **특성을 획득** |
| notify | `NotifyRecruit` | 동료 발견 / 부대에 들어왔습니다 | **동료 복귀 / 부대에 복귀했습니다** |
| item | `LightHelmetLegendaryDihya` | 디흐야 대부분이 | **디흐야의 왕** |
| element | `HuntBonus_PrintsFriendly` | 야생 동물이 아닌 것 같습니다 | **일반적인 야생 동물은 아닌 것 같습니다** |
| element | `E1CavePathRoom5IronActivity` | 집어 들기 | **채굴하기** |
| element | `HaragPatrolGuardLeader` | …힘을 보태줘서 고맙다 | …**협조해줘서** 고맙다 |
| skill | `CaptainSkill` | 부대에게 충격 주기 | **고무하는 울림** |
| skill | `JusticeHand` | 대상이 능력으로 | **대상이 이 기술로** |
| skill | `KnockOut` | 의식 상실 | **포획** |
| skill | `PrisonerFree` | 도망치세요! | **해방** |
| skill | `ArterialPrecision` | 정밀한 동맥 | **동맥 찌르기** |
| status | `OnYourGuard` | 경계 태세 | **반격 태세** |
| status | `Bloodthirsty` | 항응고 무기 | **출혈 유발** |
| status | `Poisoner` | 독성 무기 | **독발린 무기** |
| status | `Replay` | 두 번째 기회 | **행동폭증** |
| status | `Savagery` | 야만성 | **응징** |
| status | `Tired` | 피로함 | **피로** |
| status | `Watchful` | 언제나 경계 | **경계 태세** |
| trait | `AlazarLover` | 애호가 | **태생** |
| trait | `EdoranLover` | 애호가 | **태생** |
| trait | `GosenbergLover` | 애호가 | **태생** |
| trait | `HaragLover` | 애호가 | **태생** |
| icon | `DlgFinish` | 완수 | **처형** |
| icon | `UnitFleeBattle` | 도망치세요! | **도망** |
| mission | `RatInvasion` | 몰살 | **해충 구제:** |
| mission | `Ruin` | 위치 찾기 | **탐사:** |
| mission | `TrackDown` | 포획하기 | **납치:** |
| mission | `DesignedMission` | 요청한 도움 | **의뢰:** |
| mission | `Harvest` | 수집 | **수거:** |
| mission | `Assassinate` | 암살 | **암살:** |
| mission | `Bounty` | 완전한 제거 | **섬멸:** |
| mission | `BountyAlazar` | 완전한 제거 | **섬멸:** |
| mission | `BountyGosenberg` | 완전한 제거 | **섬멸:** |
| mission | `BountyHarag` | 완전한 제거 | **섬멸:** |
| mission | `BountySkelmar` | 완전한 제거 | **섬멸:** |
| mission | `WeeklyBounty` | 완전한 제거 | **섬멸:** |
| fiefMission | `MissionAudience_44` | 완전한 제거 | **섬멸:** |

**붐민호 값 통째 적용(2건)**: `element/LaheartEndLaheart`, `element/SheepFisheryRefugeeWoman`

### 3-3. [C] 전역 조사 자동 교정 — 413곳 / 104 토큰 (359 노드)

토큰 표시명의 받침으로 조사를 계산해 **이/가·을/를·은/는·과/와 4계열**과
**토큰 뒤 리터럴 `이(가)/을(를)`** 을 교정한다. (v2는 이/가만·패턴 4개)

**상위 교정 토큰 (건수)**

| 토큰 | 표시명 | 건수 |
|---|---|---|
| `DamageBonusPercent` | 피해 | 118 |
| `DamageTakenPercent` | 받은 피해 | 40 |
| **`DamageReducePercent`** | 받은 피해 | **24** ← 7.png 원인(v2 누락) |
| **`CritHitPercent`** | 치명타 | **23** ← 8.png 원인(을→를, v2 범위 밖) |
| `CritHitDamageBonusPercent` | 치명 피해 | 23 |
| `Armor` | 갑옷/기본 갑옷 | 12 |
| `Fervor` | 열의 | 12 |
| `Fief_Currency_Power` / `Fief_Currency_Money` | 권력/금화 | 8 / 8 |
| `Fief_Val_Happy` | 행복도 | 6 |
| `Loaded` | 장전 | 5 |
| `BeastInfluence` | 야수 영향력 | 5 |
| … (총 **104 토큰**) | | **413** |

- 토큰 뒤 **리터럴 `이(가)/을(를)` 확정: 118건** (예: `[Loaded]을(를)`).
- `DamageBonusPercent`는 시트별 표시명이 `피해`(받침 X → 가/를)로 일관돼 다수 교정됐다.

---

## 4. `texts_ko.xml` 수정 내역 — [D] 15건 (v2 승계)

`texts_ko.xml` 은 `<t id="…">` 구조라 **xpath(`//t[@id='…']`)로 노드 통째 교체**한다.

### 4-1. 개별 치환 — 11건

| id | 현행(v148) | 적용값 |
|---|---|---|
| `action_explored` | 빌리기 | **돌아가기** |
| `dialog_cost` | `::cost::개를` | **`::cost:: 을(를)`** |
| `strategy_desc` | 내용을 잃고 | **내용을 읽고** |
| `dialog_requires` | `::cost::을(를) 들어야` | **`::cost:: 필요`** |
| `add_companion` | 부대에 추가 | **부대에 복귀시키기** (group: `counter_garnison`) |
| `defended_place` | 방어한 위치 | **탈환할 위치** |
| `gather_def_action` | 집어 들기 | **채집하기** |
| `leave_companion` | 동료 버리기 | **동료 대기시키기** (group: `counter_garnison`) |
| `ambush_roaming` | 매복이다! | **기습!** |
| `attack_surprise_roaming` | 매복이다! | **기습!** |
| `gain_companion` | 동료와 ::value:: 관계입니다. | **동료와 관계 ::value::** |

### 4-2. 붐민호 값 통째 적용 — 4건

`trade_log_buy`, `trade_log_sell`, `cure_all_injuries`, `repair_all_armors`

> **중복 id 함정**: `add_companion`/`leave_companion` 은 `texts_ko.xml` 에 id가 **2곳** 존재한다
> (전역 LMB 툴팁 / `counter_garnison` 그룹). xpath를 `//g[@id='counter_garnison']/t[@id='…']` 로
> **그룹 한정**해 지정했고, 전역 LMB 툴팁은 **오염되지 않도록** 검증(§8)에서 확인한다.

---

## 5. ambiguous 2종 — 인게임 관찰로 표시명 확정

같은 토큰ID가 여러 시트에 존재해 **표시명 후보가 갈리고 조사 판정이 엇갈린** 2종은 1차 빌드에서 보류했었다.
이후 **인게임에서 실제 표시명을 관찰**해 어느 시트 이름으로 해소되는지 확정하고, 표시명을 고정(override)했다.

| 토큰 | 후보 (시트) | 인게임 표시 | 처리 |
|---|---|---|---|
| `[Inhalation]` | item "흡입"(받침 O) / **status "흡입제"**(받침 X) | **흡입제** | 12곳 확정 (원문 조사가 이미 가/를=정답 → 값 변화 없음) |
| `[Lucky]` | trait "행운"(받침 O) / **status "향상된 정밀도"**(받침 X) | **향상된 정밀도** | 1곳 교정 `[Lucky]을 → [Lucky]를` |

```python
TOKEN_NAME_OVERRIDE = {
    "Inhalation": {"흡입제"},        # item"흡입" vs status"흡입제"
    "Lucky":      {"향상된 정밀도"},  # trait"행운" vs status"향상된 정밀도"
}
```

- 두 토큰 모두 **status 시트 표시명**으로 해소됨(인게임 실측).
- 결과: **ambiguous 0** (보류 제거), patch nodes 408→409, fixes 412→413, 토큰 103→104.

> 교훈: 중복 토큰ID로 표시명이 갈릴 때 **인게임 실측이 유일한 확정 근거**다(추정 금지).

---

## 6. 엔진 위임 — 괄호형 표기 `이(가)/을(를)` 는 건드리지 않음

치환 지점(`::변수::`, `[Token]`, `<태그>`) 뒤에 오는 **괄호형** `이(가)`·`을(를)`·`은(는)`·`와(과)` 는
**게임이 런타임에 올바른 조사로 해소하는 표기**로 보고 **그대로 둔다**. (v2/v3 모두 미접촉)

- 근거: 시로의 **공식 한국어(v148)** 자체가 이 표기를 광범위하게 쓴다.
  - 예: `::name::이(가) 죽었습니다.`, `::name1::와(과) ::name2::은(는) …`, `[FiefPlace_Throne]을(를) 건설합니다.`
- 반대로 **괄호 없는 조사**(`[DamageBonusPercent]이`)는 엔진이 해소하지 않아 그대로 노출된다 → 이것이 v2/v3의 **교정 대상**.
- v3의 [C]는 `[Token]` 뒤 괄호형도 **확정된 표시명 기준의 단일 조사로 환원**한다(위험 없음: 표시명 후보가 모두 동일 판정).

> 인게임 확인 항목: 괄호형이 실제로 조사로 해소되어 보이는지(리터럴 `(가)`/`(를)` 노출 없음) 육안 확인 권장.

---

## 7. 패치 규격 — WTMM `xmlMerge`

- **패키지 포맷**: `JACKOB_WARTALES_MOD_V1` (zip 루트 = `manifest.json` + `patches/*.json` + `README.txt`)
- **오퍼레이션**: `xmlMerge` ×2

| entry (res.pak 내부 경로) | source | 방식 |
|---|---|---|
| `lang/export_ko.xml` | `patches/export_ko.json` | 시트+id 로 노드 통째 교체 |
| `lang/texts_ko.xml` | `patches/texts_ko.json` | xpath(`//t[@id='…']`) 로 노드 통째 교체 |

- **패치 포맷**: `JACKOB_XML_PATCH_V1`
- WTMM의 `xmlMerge` 엔진은 `xpath` 있으면 `SelectSingleNode(xpath)` → `ReplaceChild`,
  없으면 `root > sheet[@name==sheet]` 안에서 자식 이름이 `id`인 노드를 `ReplaceChild`. → LauncherPatches.V030.cs

> **함정 1 — markup**: `texts_ko.xml` 에는 `<::color0::>…</::color0::>` 워테일즈 전용 마크업이 있다.
> 표준 XML 파서가 거부하므로 WTMM이 **마스킹 후 파싱·원복**해야 한다(정규식 `</?::[^<>]*::>`).
> **함정 2 — 중복 id**: 동일 노드명이 시트별로 존재. `xmlMerge` 는 지정한 `sheet` 범위에서만 찾으므로 다른 시트는 안전.

생성기: work/_make_jackob_otrans_v3.py
산출물: mods_jackob/한국어오역수정_v3.zip

---

## 8. 검증 (생성기 내부 자동 검증)

생성기는 다음을 자동 검증하며, 전부 통과해야 zip을 쓴다.

1. **export 조각 well-formed** — 409개 xml 조각 파싱 OK
2. **texts 조각 well-formed** — 15개 xml 조각 파싱 OK
3. **export 교체 시뮬레이션** — 바닐라에 순서대로 노드 치환 → 결과 문서 well-formed OK
   (시트별 대상 노드의 open/close 태그가 **정확히 1개씩**인지 확인 → 중복 차단)
4. **오역 잔존 = 1** — `부정적 특성 한 가지를 취소할 수 있습니다` 가 **DrinkMate(정상) 1건만** 남음
5. **조사 잔존 = 0** — 패치 결과물을 표시명 받침 기준으로 **재스캔**해 교정 누락 0
6. **texts 교체 시뮬레이션** — xpath 대상 치환 → 마크업 마스킹 후 well-formed OK
7. **texts 중복 id 대상 검증** — `[LMB] 주둔시키기`·`[LMB] 부대에 추가`(전역 툴팁)는 **그대로**, `counter_garnison` 그룹 노드는 **치환됨**

**실행 로그 (요약)**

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

**인게임 결과**: v3 적용 후 **정상 동작 확인**(사용자, 2026-12-02). 7.png(`받은 피해가`)·8.png(`치명타를`) 교정 확인.

---

## 9. 적용 / 롤백

### 필수 전제 — WTMM 마크업 마스킹 정규식 수정
v3는 `texts_ko.xml` 을 건드리므로, **마스킹 정규식이 `</?::[^<>]*::>`(여는/닫는 태그 모두)** 인 WTMM이 필요하다. (v2 §9 참조)

### 적용
- **실사용(인게임) 폴더**: `C:\Games\WTMM` / **빌드 공간**: `C:\k8\WTMM`
  - ⚠️ 재빌드 시 **두 곳 모두** exe를 갱신해야 인게임에 반영된다.
- WTMM 실행 → `한국어오역수정 v3` 체크 → **[변경 적용]** → 게임 실행.
- v2/`v1.2.0`이 설치돼 있으면 **먼저 Off/Uninstall** 후 v3 적용.
- 같은 파일명·버전으로 갱신한 경우 **한 번 Off → On** 해야 재적용된다.

### 인게임 확인 항목
- 7.png: 외로운 늑대 — `받은 피해가` (조사 `가`)
- 8.png: 민첩 — `치명타를` (조사 `를`)
- `[Inhalation]` → 흡입제가/흡입제를 · `[Lucky]` → 향상된 정밀도를
- 괄호형 표기(`::name::이(가)` 등)가 게임에서 **조사로 해소**되어 보이는지(리터럴 노출 없음)
- **상태: 정상 동작 확인**(2026-12-02) / 전역 조사 육안 대조 진행 중

### 롤백
- WTMM에서 모드 **Off** 또는 **Uninstall** → vanilla `export_ko.xml`·`texts_ko.xml` 복원(원본 res.pak 보존).

---

*작성: 2026-12-02 — v2의 하드코딩 조사 교정을 **토큰→표시명 자동 매핑**으로 전면 재작성한 **v3 총망라판**(`legbreaker.ko-fix3`). 7.png(`받은 피해이`)·8.png(`치명타을`)를 비롯해 **413곳/104 토큰** 조사를 교정하고 조사 잔존 0을 검증. `Inhalation`/`Lucky`는 인게임 관찰로 표시명 확정(보류 0). 상세 절차는 작업일지.md §13-67 참고.*
