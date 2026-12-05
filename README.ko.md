# 한국어 번역 수정 — 오역·미번역·표기·조사 총망라 (v3.2.0)

[English](README.md) · **한국어**

전역 조사(이/가·을/를·은/는·과/와)를 자동 교정하는 한국어 번역 패치.

## 설치 / 다운로드

1. 이 저장소의 **Releases** 에서 최신 `korean-fix.zip` 을 내려받는다.
2. **WTMM**(Wartales Mod Manager)을 실행하고, WTMM 폴더의 `mods` 에 zip 을 넣는다(창에 드래그 앤 드롭도 가능).
3. 목록에서 이 모드를 체크하고 **Deploy** 를 누른다.
4. 되돌리려면 WTMM에서 이 모드를 Off 하거나 삭제(Uninstall)한다.

> 환경: **WTMM 런처** · **Wartales v1.0.48274** · 모드 패키지 `korean-fix.zip` (v3.2.0, id `legbreaker.ko-fix3`)

---

> 대상 게임: **Wartales** (Shiro Games), v1.0.48274
> 수정 대상: `res.pak` 내 **`lang/export_ko.xml`** + **`lang/texts_ko.xml`**
>   - `export_ko.xml`: 시트+id 노드 통째 교체 — **총 414개 노드** (이 중 **359개**가 조사 교정 노드)
>   - `texts_ko.xml`: `//t[@id]` xpath 노드 통째 교체 — **총 16개 노드**
> 작성일: 2026-11-24 (v1.0.0) / 최종 갱신: 2026-12-06 (v3.2.0) / 산출물: korean-fix.zip (v3.2.0, id `legbreaker.ko-fix3`, author `legbreaker`, 30,141 bytes)
> 생성기: work/_make_jackob_otrans_v3.py
> ※ 이 문서는 v1.0.0 → v3.2.0 전 버전 기록을 하나로 통합한 단일 문서다.
> 관련 작업일지: 작업일지.md §13-33 (30차) → §13-67 (63차)
> 변경 이력: 문서 **맨 아래 §11** — 새 수정은 위쪽이 아니라 **그 아래에 날짜 오름차순(오래된→최신)** 으로 누적

본 문서는 워테일즈 한국어 번역의 **미번역·오역·비표준 표기·조사 오류**를 **하나의 JACKOB 모드**로 교정한 기록이다.
최신 모드 **v3**(`legbreaker.ko-fix3`)는 v1.2.0(8건)·v2.0.0(붐민호 선별)·전역 조사 교정을 **포함(승계)** 하면서,
전역 조사 교정을 **"패턴 4개 하드코딩"에서 "토큰 → 표시명 자동 매핑 + 받침 계산"으로 전면 재작성**했다.

확인·검증된 사실만 서술한다.

---

## 0. 요약 (TL;DR)

| 항목 | 내용 |
|---|---|
| 수정 범위 | `export_ko.xml` **414 노드**(조사 교정 359 + v3.1.0 선수상/퀘스트 5) + `texts_ko.xml` **16 노드** |
| [A] v1.2.0 유지 | **8건** — item/등 받침대(미번역), bonus(오역 6), skill/감옥 포도주(설명 명확화) |
| [B] 신규 개별 교정 | **48건** — 붐민호 선별(개별 치환 41 + 통째 2) + v3.1.0 선수상 접미어 4 + 헥터 요구문구 1. v2 승계 |
| **[C] 전역 조사 교정** | **413곳 / 104 토큰** — `이/가`·`을/를`·`은/는`·`과/와` + 토큰 뒤 리터럴 `이(가)/을(를)` |
| [D] texts_ko.xml | **16건** — UI 문자열 11 + 붐민호 통째 4 + v3.2.0 선술집 교대보고서 1 |
| v3 대비 핵심 | ① 하드코딩 폐기 → **자동 매핑**(누락 재발 차단) ② **을/를·은/는·과/와**까지 확장 ③ v2 누락 토큰(`DamageReducePercent`)·목적격(`CritHitPercent]을`) 포함 |
| 7.png 교정 | `[DamageReducePercent]이` → **`[DamageReducePercent]가`** (받은 피해가) |
| 8.png 교정 | `[CritHitPercent]을` → **`[CritHitPercent]를`** (치명타를) |
| v3.2.0 교정 | 선술집 교대근무 보고서 `gain_speciality` — "특선 요리 … 해제했습니다" → **"특기 … 획득했습니다"** |
| ambiguous | **0** — `[Inhalation]`/`[Lucky]`는 인게임 관찰로 표시명 확정(§6) |
| 패치 방법 | JACKOB **`xmlMerge`** (`JACKOB_XML_PATCH_V1`) — export는 시트+id, texts는 xpath |
| 검증 | 조각 well-formed + 교체 시뮬레이션 + 오역 잔존(정상 DrinkMate 1건) + **조사 잔존 0** + texts 중복 id 대상 확인 → **전부 통과** |
| 인게임 확인 | **정상 동작 확인**(사용자, 2026-12-02) |
| 롤백 | WTMM에서 모드 Off / Uninstall → vanilla 복원 |
| 전제(중요) | `texts_ko.xml`을 건드리므로 **WTMM 마크업 마스킹 정규식 수정 필요**(§10) |

핵심 한 줄:
> v1.2.0이 "검증이 명확한 8건"이었다면, v2는 붐민호 패치를 EN 원문 기준으로 재판정하고 전역 조사까지 끌어안은 **총망라판**이고,
> v3는 전역 조사를 **토큰의 표시명을 읽어 받침으로 계산하는 결정론적 자동 교정**으로 재작성해
> "같은 표시명을 쓰는 토큰 누락"(`DamageReducePercent`)·"다른 조사 계열"(`을/를`)까지 빠짐없이 잡는다.

---

## 1. 계보 — v1.0.0 → v1.2.0 → v2.0.0 → v3.x

### 1-1. v1.0.0 (2026-11-24) — 확실한 8건

워테일즈 한국어 번역의 세 가지 문제를 **하나의 JACKOB 모드**로 수정한 최초 버전이다.

- **(A) 고유 설명 미번역 1건** — `BeltAccPushDistance`(등 받침대, item 시트)의 고유 설명(플레이버)이
  **영어 원문 그대로**여서 한국어 번역을 새로 넣었다. (한국어 번역이 아예 없던 케이스 → §4-1-2)
- **(B) 오역 6건** — "부정적 특성을 제거한다"로 잘못 번역된 bonus 시트 6개 문구를 바로잡았다.
  원인(**번역 메모리 오염**) → 한/영/불 **3종 대조 근거** → 데이터(`data.cdb`) 근거까지 함께 기록한다. (§4-1-1)
- **(C) 설명 명확화 1건** — `S_Captured_7_2`(감옥 포도주, skill 시트)의 노업글/업글 설명이 실제 코드 동작과
  뒤섞여 헷갈리므로 코드 기준으로 정리했다. (이름은 원문과 일치 → 유지 → §4-1-3)

> **통합·개명**: 기존 `한국어오역수정_부정적특성제거`(bonus 6건 전용)에 위 (A)를 합치고,
> 이름을 **`한국어오역수정`** 으로 바꾸었다. (id `local.ko-fix`)

### 1-2. v1.2.0 (2026-12-01) — 감옥 포도주 명확화 추가

v1.0.0에 **(C) 감옥 포도주 설명 명확화**를 더해 **8건**을 확정했다. (id `local.ko-fix`, 인게임 정상 동작 확인)

### 1-3. v2.0.0 (2026-12-02) — 붐민호 선별 + 전역 조사(이/가) 총망라

- **붐민호(BOOM) 한글패치**를 입수해 대조하던 중, **개별 오역·비표준 표기·전역 조사 오류**가 다수 확인됐다.
- 붐민호 패치는 **옛 바닐라 기준**이라 최신(v148)과 어긋나므로, **그대로 병합하지 않고** EN 원문으로 항목별 재판정했다.
- 그 결과를 v1.2.0에 얹어 새 모드로 낸 것이 v2다. (id `local.ko-fix2`)
  - v1.2.0(8건) + 붐민호 선별(43) + **전역 조사(이/가) 교정 160 노드** + texts UI(15)를 하나로 묶은 **총망라판**.
  - 단, 전역 조사는 **패턴 4개를 코드에 하드코딩**한 방식이었다.

> ⚠️ v2/`v1.2.0`(`local.ko-fix2`/`local.ko-fix`)과 **같은 파일(export_ko.xml·texts_ko.xml)을 건드리므로 동시 적용 금지**.
> 이전 버전이 설치돼 있으면 먼저 Off/Uninstall 후 v3를 적용한다.

### 1-4. v3.x (2026-12-02~) — 전역 조사를 **자동 매핑**으로 전면 재작성

v2의 전역 조사(하드코딩)는 인게임 테스트에서 두 한계가 드러났다:

- **7.png — `받은 피해이`**: `[DamageReducePercent]`가 v2 패턴에서 **누락**(같은 "받은 피해" 표시명인 `DamageTakenPercent`만 있었음).
- **8.png — `치명타을`**: v2는 **주격 이/가만** 다뤘고, 목적격 `을/를`은 **애초에 범위 밖**이었다.

→ 조사를 **토큰ID가 아니라 "표시명의 받침"으로 결정**하는 방식으로 재설계한 것이 **v3**다.
표시명을 자동으로 읽어 계산하므로 **패턴 누락·계열 누락이 원천적으로 사라진다.** (§3)

---

## 2. 대조 기준 (4자)

붐민호 선별([B]) 및 오역 판정에 사용한 대조 기준은 다음과 같다.

| 기호 | 의미 | 출처 |
|---|---|---|
| V | 구바닐라 시로 번역 | boomminho repo `b8be798` (게임 version 137) |
| B | 붐민호(BOOM) 패치 | boomminho repo `HEAD` |
| C | 현재 게임 v148 시로 번역 | res/lang |
| EN | 현재 v148 영문 원문 | res/lang/*_en.xml |

- V와 C는 **둘 다 시로게임즈 공식 한국어**이고, 차이는 오직 **시점(버전)** 뿐이다.
- **V↔B** = BOOM이 바꾼 것 / **V↔C** = 시로게임즈가 나중에 스스로 바꾼 것. C는 "BOOM이 바꾼 게 이미 시로에게 처리됐는지" 판정용.

**판정 원칙**
1. B(붐민호)는 옛 바닐라 기준 → 최신 C와 다름.
2. 그렇다고 B가 항상 낫지도 않음 → **B가 EN 원문과 어긋나는 항목도 다수**.
3. 따라서 채택은 **EN 원문 대조**로 판정하되, **사용자가 "붐민호대로" 명시 확정한 항목은 그 결정을 우선**(§4-2에 근거 기록).

4자 대조 원본: work/_review_out.txt / 사용자 선택 원본: reference/gdme.md

---

## 3. 교정 원리 — 토큰 → 표시명 자동 매핑

워테일즈 본문에서 `[TokenName]` 은 게임이 런타임에 그 노드의 **표시명(`<name>`)** 으로 치환한다.
따라서 토큰 뒤에 붙는 조사는 **표시명 마지막 음절의 받침 유무**로 결정론적으로 정해진다.

| 받침 | 이/가 | 을/를 | 은/는 | 과/와 |
|---|---|---|---|---|
| **있음** | 이 | 을 | 은 | 과 |
| **없음** | 가 | 를 | 는 | 와 |

- **표시명 맵 구축**: v3는 바닐라+[A]+[B] 결과에서 `token_names[노드ID] = {<name> 표시명들}` 을 만든다(**4,558개**).
- **판정**: `last_hangul`(마지막 한글 음절) + `has_batchim`(`(ord−0xAC00) % 28 ≠ 0`) 로 조사를 계산한다.
- **매칭 정규식**: `\[([A-Za-z_]\w*)\](이\(가\)|을\(를\)|이|가|을|를|은|는|과|와)(?![가-힣])`
- **보류(ambiguous)**: 같은 토큰ID가 여러 시트에 있어 표시명 후보가 갈리고 **조사 판정이 엇갈리면** 치환하지 않는다(오교정 방지). → v3에서는 **0건**(§6에서 해소).
- **미해석 토큰**: `<name>` 이 없는 의사 토큰(`DMG`·`XX`·`LMB` 등)은 판정 불가 → 자동 스킵.
- **patch 노드**: 바닐라 대비 **달라진 노드만** 수집(조사 교정 + [A]/[B] 개별 교정).

> 왜 v2처럼 "패턴 나열"이 위험한가: 표시명이 "받은 피해"인 토큰이 **2개**(`DamageReducePercent`·`DamageTakenPercent`)인데
> v2는 1개만 나열해 절반을 놓쳤다. **표시명 기준 자동 계산**은 이 함정이 구조적으로 없다.

---

## 4. `export_ko.xml` 수정 내역

### 4-1. [A] v1.2.0 유지 — 8건

v1.2.0의 8건을 **그대로 포함**한다. (상세 근거는 아래 4-1-1·4-1-2·4-1-3)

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

#### 4-1-1. bonus 오역 6건 — 원인(TM 오염)과 근거

**계기** — 사용자가 인게임에서 관찰한, 한국어상 "부정적 특성이 제거된다"고 **표기된** 수단은 여러 개였다.
그러나 실제로 동작하는지는 별개라는 의심에서 출발했다.

| 인게임 조작 | 표기된 이름 | 사용자의 관찰 |
|---|---|---|
| `G` 키 | **술친구** | "이건 진짜 될 것 같음" |
| `W` 키 → 교역과 제작 | **흠잡을 데 없는 사람** | "포로 넘기면 영향력을 20 주는 건지, 부정적 특성을 지워주는 건지 헷갈림" |
| `W` 키 → 수수께끼와 지혜 | **구제업자** | "쥐 소굴 소탕하면 영향력 50 주는 건지, 부정적 특성을 지워주는 건지 헷갈림" |

→ 결론: **"헷갈린다"가 정답에 가깝다.** 실제로는 **영향력을 주는 보상**이며, 한국어 설명이 오역이다.

**전수 조사** — `res/lang/export_ko.xml` 에서 "부정적/해로운 특성 … 제거"로 보이는 항목을 전수 조사하면 **9개**다.

| 구분 | id / 위치 | 한국어 표기 | 판정 |
|---|---|---|---|
| 정상 | `DrinkMate` (L88502) | 최고의 친구 2명이 … 부정적 특성 한 가지 취소 | **정상 (실제 수단)** |
| 정상 | `RepentanceLight` (L91928) | 동료에게서 부정적 특성 하나를 제거 | **정상 (실제 수단)** |
| 정상 | `RepentanceTules` (L91932) | 동료에게서 부정적 특성 하나를 제거 | **정상 (실제 수단)** |
| 정상 | 면죄 (`FiefdomChurch01*Priest*` `props.tipText`, L8842·L8868) | 동료에게서 해로운 특성 하나를 제거 | **정상 (실제 수단)** |
| **오역** | `MisanthropicTroop` (L88505) | … ::value:: 영향력으로 … 부정적 특성 한 가지 취소 | **오역** |
| **오역** | `FirecampUpgrade2_Influence` (L88623) | … 영향력을 ::value::씩 … 부정적 특성 한 가지 취소 | **오역** |
| **오역** | `InfluenceGainAssassinationMission` (L88866) | … 영향력도 ::value:: … 부정적 특성 한 가지 취소 | **오역** |
| **오역** | `InfluenceGainTradeGoods` (L88926) | … 영향력도 ::value:: … 부정적 특성 한 가지 취소 | **오역** |
| **오역** | `InfluenceGainPrisonnersGiven` (L88932) | … 영향력도 ::value:: … 부정적 특성 한 가지 취소 | **오역** |
| **오역** | `InfluenceGainRatNest` (L88956) | … 영향력도 ::value:: … 부정적 특성 한 가지 취소 | **오역** |

> **정상 계열(실질 2계열)의 근거**: 영문/불문에서도 동일하게 "부정적 특성 취소/제거"로 되어 있다.
> - `DrinkMate` EN: `…cancel one negative trait each for ::value:: Influence.` / FR: `…annuler un trait négatif chacun en échange de ::value:: Influence.` → 일치.
> - `RepentanceLight`/`RepentanceTules` EN: `Removes a negative trait from a Companion.` → 일치.
> - 면죄: 교회/드루이드 사제 다이얼로그의 `props.customTxt = 면죄`, `props.tipText = 동료에게서 해로운 특성 하나를 제거합니다.` → 실제로 특성을 제거하는 선택지.
> - **뉘우침=면죄 (동일 서비스)**: 영지 교회에서 동료의 부정적 특성 1개를 제거하는 **하나의 서비스**다. 데이터상 정의는 영지 법령(`fiefLaw` `RepentanceLight`/`RepentanceTules` → 이벤트 `Fief_Mandate_RepentanceLight`/`Tules`)이고, 인게임에서 실제로 누르는 버튼 라벨이 면죄(EN 원문 `Absolve`)다. `data.cdb`에서 특성을 제거(`learn:false`)하는 이벤트는 이 Light/Tules **2건뿐**이므로 두 표기는 같은 서비스를 가리킨다. (면죄의 실제 실행 로직은 `hlboot.dat` 하드코딩이라 정황 근거 기반.)

**한/영/불 3종 대조 (오역 6건)** — 각 항목의 **한국어(오역) ↔ 영문 ↔ 불문**을 나란히 둔다. 영문·불문은 6건 모두 "영향력 획득"이다.

`MisanthropicTroop` (인간 혐오 부대)

| 언어 | 문장 |
|---|---|
| KO (오역, L88505) | 관계 화면에서, 적 2명은 **::actionName::** 행동을 하여 ::value::의 영향력으로 `반사회적 인격장애자` **영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88505) | On the Relationships screen, two enemies can use the **::actionName::** action to **gain the `Sociopath` trait for ::value:: Influence.** |
| FR (L88398) | Dans l'écran des Relations, l'action **::actionName::** permet à deux ennemis de **gagner le trait `Sociopathe` en échange de ::value:: Influence.** |
| **정정** | 관계 화면에서, 적 2명은 **::actionName::** 행동을 하여 ::value::의 영향력으로 `반사회적 인격장애자` **특성을 얻을 수 있습니다.** |

> 즉 인간 혐오 부대는 **적에게 "반사회적 인격장애자" 특성을 부여**하는 능력이며, 특성 제거가 아니다.
> (한국어는 `::value::의 영향력으로` 뒤에 문장이 한 번 더 이어 붙어 문법까지 깨져 있다.)

`FirecampUpgrade2_Influence` (야영지 강화 — 영향력)

| 언어 | 문장 |
|---|---|
| KO (오역, L88623) | 행복도가 최대일 때, 추가되는 행복도 1포인트마다 **영향력을 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88623) | At maximum Happiness, each additional Happiness point **grants ::value:: Influence.** |
| FR (L88516) | Quand le bonheur est au maximum, chaque point de bonheur supplémentaire **rapporte ::value:: Influence.** |
| **정정** | 행복도가 최대일 때, 추가되는 행복도 1포인트마다 **영향력을 ::value::씩 획득합니다.** |

`InfluenceGainAssassinationMission`

| 언어 | 문장 |
|---|---|
| KO (오역, L88866) | 암살 임무를 완료하면 **영향력도 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88866) | Completing an Assassination mission **also generates ::value:: Influence.** |
| FR (L88759) | Réussir un contrat d'Assassinat **génère également ::value:: Influence.** |
| **정정** | 암살 임무를 완료하면 **영향력도 ::value:: 생성됩니다.** |

`InfluenceGainTradeGoods`

| 언어 | 문장 |
|---|---|
| KO (오역, L88926) | 교역품을 정가보다 더 높은 가격으로 팔면 **영향력도 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88926) | Selling Trade Goods at a higher price than their list price **also generates ::value:: Influence.** |
| FR (L88819) | Vendre des Marchandises plus chères que leur prix de référence **génère également ::value:: Influence.** |
| **정정** | 교역품을 정가보다 더 높은 가격으로 팔면 **영향력도 ::value:: 생성됩니다.** |

`InfluenceGainPrisonnersGiven` (인게임 표기: **흠잡을 데 없는 사람**)

| 언어 | 문장 |
|---|---|
| KO (오역, L88932) | 포로를 넘기면 **영향력도 ::value:: 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88932) | Turning in prisoners **also grants ::value:: Influence.** |
| FR (L88825) | Livrer des prisonniers **rapporte également ::value:: Influence.** |
| **정정** | 포로를 넘기면 **영향력도 ::value:: 생성됩니다.** |

`InfluenceGainRatNest` (인게임 표기: **구제업자**)

| 언어 | 문장 |
|---|---|
| KO (오역, L88956) | 쥐 소굴을 소탕하면 **영향력도 ::value:: 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.** |
| EN (L88956) | Purging a Rats' Nest **also grants ::value:: Influence.** |
| FR (L88849) | Nettoyer un Nid de rat **rapporte également ::value:: Influence.** |
| **정정** | 쥐 소굴을 소탕하면 **영향력도 ::value:: 생성됩니다.** |

**TM(번역 메모리) 오염 패턴** — 오역 6건의 한국어 문장은 **두 개의 서로 다른 정상 문장 조각이 잘못 합쳐진 형태**다.

```
(조각 A)  영향력을 ::value::씩 …
          ← FirecampUpgrade2_Influence 의 정상 문장 앞부분

(조각 B)  ::value::의 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.
          ← DrinkMate(술친구) 의 정상 문장 뒷부분

(오염 결과)  … 영향력을 ::value::씩 영향력으로 각각 부정적 특성 한 가지를 취소할 수 있습니다.
```

- 즉 **"영향력을 준다"는 앞부분**에 **"부정적 특성을 취소한다"는 뒷부분**이 접합되어, 의미가 정반대로 뒤집혔다.
- "영향력"이라는 단어가 한 문장에 **두 번**, "각각"이라는 단어가 **문맥 없이** 등장하는 것이 오염의 흔적이다.
- 이런 형태는 TM(문장 재활용) 기반 번역에서 **유사 키 매칭 오류**로 흔히 발생한다.

**데이터(`data.cdb`) 근거 — 실제로 주는 것은 "영향력"이다**

| 노드 | `data.cdb` 근거 | 보상 |
|---|---|---|
| `InfluenceGainPrisonnersGiven` | L93436 `"bonus": "InfluenceGainPrisonnersGiven", "value": 20` | **영향력 20** |
| `InfluenceGainRatNest` | L93920 `"bonus": "InfluenceGainRatNest", "value": 50` | **영향력 50** |
| `MisanthropicTroop` | L239426 `"id": "MisanthropicTroop"` / `"props": { "fixedValue": 300 }`, desc(FR) = "…gagner le trait Sociopathe en échange de ::value:: Influence." | 영향력 300 소모 → **특성 획득** |
| `FirecampUpgrade2_Influence` | L239777 `"id": "FirecampUpgrade2_Influence"`, `"notes": "Uses only for display purposes"` | 표시용 영향력 보상 |

→ 사용자가 헷갈렸던 **"20"과 "50"은 부정적 특성 제거 비용이 아니라, 각각 영향력 20·50을 준다는 값**이다.
(흠잡을 데 없는 사람 = 포로 넘기면 영향력 20, 구제업자 = 쥐 소굴 소탕하면 영향력 50.)

#### 4-1-2. item 시트 "등 받침대" 고유 설명 **미번역**

**증상과 원인** — 인게임에서 **등 받침대**(벨트 악세사리) 아이템의 설명이 **영어로 표시**됐다.

- 가설 1: "한국어가 어딘가엔 있는데 단순히 안 나오는 것" → **아님**.
- 가설 2: "한국어 번역 자체가 아예 없는 것" → **맞음**.

즉 `export_ko.xml` 의 **해당 item 노드 `<desc>` 가 영어 원문 그대로** 들어가 있었다(번역 누락).
이름(`<name>`)은 한국어로 정상이므로, 인게임에서는 **이름은 한국어 / 설명만 영어**로 보인다.

**위치 — 같은 id 가 두 시트에 존재** — `BeltAccPushDistance` 는 **item 시트와 skill 시트에 각각** 있다. (같은 이름, 다른 용도)

```
[item 시트 — L61931 시작]  L65544 ~ L65547
    <BeltAccPushDistance>
        <name>등 받침대</name>
        <desc>Reinforced with wood and metal, this padded belt is easy to put on and relieves the wearer's back pain.</desc>   ← 영어 (미번역)
    </BeltAccPushDistance>

[skill 시트 — L80642 시작]  L84777 ~ L84780
    <BeltAccPushDistance>
        <name>등 받침대</name>
        <desc>사용자가 유닛을 밀치는 거리가 두 배로 늘어납니다.</desc>   ← 한국어 정상 (스킬 효과 설명)
    </BeltAccPushDistance>
```

→ 인게임 **아이템 설명**은 **item 시트** 노드를 사용한다. skill 시트 쪽은 정상이므로 건드리지 않는다.
전체 파일을 라틴문자로 시작하는 `<desc>` 로 스캔했을 때, **아이템 설명 누락은 이 1건이 유일**했다.

> **참고 (이름이 동일한 게 정상)**: 이 id 는 아이템과 그 아이템이 부여하는 **스킬(패시브)** 의 짝이다.
> **이름은 두 곳 모두 동일**하게 설계돼 있다 — KO `등 받침대` / EN `Back Brace` / FR `Gaine dorsale`(원문도 동일).
> 다른 것은 `<desc>` 뿐이다(item = 고유 설명/플레이버, skill = 효과 설명).

**한/영/불 대조 및 번역 확정**

| 언어 | 문장 |
|---|---|
| EN (export_en.xml, item L65546) | Reinforced with wood and metal, this padded belt is easy to put on and relieves the wearer's back pain. |
| FR (data.cdb, item desc L55840) | Fabriquée avec des renforts de bois et de métal, cette ceinture rembourrée s'enfile facilement pour soulager le dos. |
| KO (기존, item L65546) | *(영어 원문 그대로 — 번역 없음)* |
| **KO (정정)** | **나무와 금속으로 보강된 이 푹신한 허리띠는 착용하기 간편하며, 착용자의 허리 통증을 덜어줍니다.** |

- FR 원문이 기준(불어가 원문 언어)이며, EN 과 의미가 일치한다.
- 이 노드는 `<name>`(**등 받침대**, 유지) 과 `<desc>`(정정) 를 **둘 다 포함**해 통째로 교체한다.

#### 4-1-3. skill 시트 "감옥 포도주"(`S_Captured_7_2`) 설명 명확화

**계기 — 이름부터 의심, 설명은 더 헷갈림** — 포로 영입 동료의 7레벨 스킬군에는 `족쇄 채우기`(`S_Captured_5_2`) 외에 **`감옥 포도주`**(`S_Captured_7_2`)가 있다.

- **이름**이 "감옥에서 무슨 포도주?"라 오역 의심 → **오역 아님**. EN `Prison Wine` / FR `Vin de prison` = "감옥(밀주) 포도주".
- **효과 설명**이 노업글/업글이 서로 뒤섞여 헷갈림 → 코드와 대조 필요.

**한/영/불 원문 (원문 자체가 모호함)**

| 언어 | 노업글 `<desc>` | 업글 `<line0><desc>` |
|---|---|---|
| EN (L82160 / L82163) | Attacks of opportunity apply ::value1:: [Corrosion]. Applies [Bleeding] instead to units without armour. | Attacks of opportunity apply ::value1:: [Corrosion] or [Bleeding] if the target has no [Armor].<br/><br/>[DamageBonusPercent] increased by ::value2::% against units with [Corrosion]. |
| FR (data.cdb L190768 / L190799) | Les attaques d'opportunité appliquent ::value1:: [Corrosion]. Applique [Bleeding] aux unités sans armure à la place. | …ou [Bleeding] si la cible n'a pas d'[Armor].<br/><br/>[DamageBonusPercent] augmentés de ::value2::% contre les unités avec [Corrosion]. |

→ **이름도 설명도 번역 오류가 아니다.** EN/FR 원문 자체가 업글 설명 첫 문장을 "갑옷이 없다면 Corrosion 또는 Bleeding"으로 적어, 노업글 규칙을 뒤집은 듯 보이게 만든다(원문 문구 문제).

> 즉 이 항목은 **(B)처럼 오역을 바로잡는 것이 아니라**, 애초에 **원문 자체가 개판**이라
> 실제 코드 동작을 기준으로 **한국어를 다듬은 것(가독성 개선)** 에 해당한다.

**실제 코드 동작 (`data.cdb` L190786 script)**

```
function onHit(a) {                    // 노업글
    if (a.isOpportunityAttack()) {
        if (a.target.armor <= 0) { a.target.addStatus(Status.Bleeding); }
        else { a.target.addStatus(Status.Corrosion, vars.value1); }
    }
}
function onSkillEval(a) {              // 업글(level 2)
    if (skill.level == 2) {
        for( t in a.getTargets() ) {
            if( t.target.armor > 0 && t.target.hasStatus(Status.Corrosion)) { t.baseDamageBonus += vars.value2; }
        }
    }
}
```

- **노업글**: 기회 공격 시 — 대상 **갑옷이 없으면 [Bleeding]**, **갑옷이 있으면 [Corrosion] ::value1::** 부여.
- **업글**: 위 효과는 그대로 + **갑옷이 있고 [Corrosion]이 걸린 대상**에게 주는 피해 **+::value2::%**(50%).

→ 정리하면 **"갑옷 있음 → 부식, 갑옷 없음 → 출혈"** 이고, 업글은 **"부식이 걸린(=갑옷 있는) 대상에게 피해 보너스"** 만 추가한다.

**수정 내용 (노업글 문장 유지 + 업글은 아랫줄에 한 문장 추가)**

| 구분 | 수정 전 (KO) | 수정 후 (KO) |
|---|---|---|
| 노업글 `<desc>` | 기회 공격 시 [Corrosion]을 ::value1:: 적용합니다. 갑옷이 없는 유닛에게는 대신 [Bleeding]을 적용합니다. | 기회 공격 시, 갑옷이 있는 대상에게 [Corrosion]을 ::value1:: 부여하고,<br/>갑옷이 없는 대상에게는 대신 [Bleeding]을 부여합니다. |
| 업글 `<line0><desc>` | 대상에게 [Armor]이 없다면 기회 공격으로 [Corrosion] 또는 [Bleeding]을 ::value1:: 적용합니다.<br/><br/>[Corrosion]이 적용된 유닛을 상대로 [DamageBonusPercent]가 ::value2::% 증가합니다. | (노업글 문장 그대로)<br/><br/>갑옷이 있으면서 [Corrosion]이 걸린 대상에게 주는 피해가 ::value2::% 증가합니다. |

- 이름(`<name>`) **감옥 포도주** 는 유지.
- 노드는 `<name>` + `<desc>` + `<levels><line0><desc>` 를 **모두 포함**해 통째로 교체한다.
- 업글 설명은 **노업글 문장을 그대로 둔 채 아랫줄에 한 문장만 덧붙이는** 방식(중복 최소화).

**인게임 확인** — **2026-12-01**: 적용 후 **정상 동작 확인** — 감옥 포도주 노업글/업글 설명이 의도대로 표시됨 (사용자 확인).
(참고) 이 항목은 **오역 수정이 아니라**, 원문이 개판인 것을 **실제 코드 기준으로 한국어를 다듬은 것**으로 분류한다.

### 4-2. [B] 신규 개별 교정 — 43건 (붐민호 선별, v2 승계)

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

#### 붐민호안 채택 **확정** (EN 원문과 어긋나나 사용자 결정 우선 — 근거 기록)

아래는 EN 원문과는 어긋나지만, 사용자가 "붐민호대로" **최종 확정**한 항목이다. (기록 보존)

| 노드/ID | 적용값(붐민호안) | EN 원문 | 참고 |
|---|---|---|---|
| `icon/DlgFinish` | 처형 | **Finish** | UI 버튼 "완료" 의미. "처형"은 과잉 |
| `skill/PrisonerFree` | 해방 | **Run!** (기술명) | 기술 표시명이 "Run!" |
| `skill/KnockOut` | 포획 | **Knock Out** (기술명) | "포획"은 설명문 표현 |
| `item/LightHelmetLegendaryDihya` | 디흐야의 왕 | most **dihyas**(복수) | "왕"은 원문에 없음 |
| `notify/NotifyRecruit` | 동료 복귀 / 부대에 복귀 | found / **joined** | 원문은 "합류" |
| `trait/*Lover` ×4 | 태생 | **Enthusiast** | 원문은 "애호가" |
| `status/Poisoner` | 독발린 무기 | **Poisoned Weapon** | "독발린" 비표준 표기 |

자연스러움 우선으로 확정된 5항목: `mission/Harvest`(수거:), `mission/Assassinate`(암살:),
`@ambush_roaming`·`@attack_surprise_roaming`(기습!), `@gain_companion`(어순), `skill/ArterialPrecision`(동맥 찌르기).

#### 미채택 (의도적 제외)

| 항목 | 결정 | 이유 |
|---|---|---|
| `자치군` → `백작령` | **유지(미채택)** | 로어상 백작이 다스리는 곳/아닌 곳이 섞여 **전역 일괄 `백작령`은 틀림**. EN도 `County`/`Province`/`Region`/`Territory`/`Archipelago`를 구분 |
| `data.cdb` 밸런스 31건 | **전부 제외** | 밸런스 파괴 요소 → 바닐라 존중 |
| `names.yml` 캐릭터 이름 | **미포함** | 범위 밖 |

> **[향후 과제] C안(상황별 분기)**: 백작 없는 지역(틸트렌 등)만 `자치군`, 백작이 있는 지역(아르트·오르만스·라이겔)은 `백작령`으로 분기.
> 다만 일반문 약 82곳은 각 퀘스트를 추적해 지역을 판별해야 해 작업량이 큼.

### 4-3. [C] 전역 조사 자동 교정 — 413곳 / 104 토큰 (359 노드)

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

## 5. `texts_ko.xml` 수정 내역 — [D] 16건

`texts_ko.xml` 은 `<t id="…">` 구조라 **xpath(`//t[@id='…']`)로 노드 통째 교체**한다.

### 5-1. 개별 치환 — 11건 (v1·v2 승계)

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

### 5-2. 붐민호 값 통째 적용 — 4건

`trade_log_buy`, `trade_log_sell`, `cure_all_injuries`, `repair_all_armors`

> **중복 id 함정**: `add_companion`/`leave_companion` 은 `texts_ko.xml` 에 id가 **2곳** 존재한다
> (전역 LMB 툴팁 / `counter_garnison` 그룹). xpath를 `//g[@id='counter_garnison']/t[@id='…']` 로
> **그룹 한정**해 지정했고, 전역 LMB 툴팁은 **오염되지 않도록** 검증(§9)에서 확인한다.

### 5-3. v3.2.0 추가 — 선술집 교대근무 보고서 `gain_speciality` 1건

`<g id="tavern">` 그룹의 교대근무 보고서 알림 노드 1건을 교정했다. (v3.2.0 신규)

| id | 현행(v148) | 적용값 |
|---|---|---|
| `gain_speciality` | `<b>::name::</b> 이(가) **특선 요리** `<trait>::trait::</trait>을(를) **해제**했습니다.` | `<b>::name::</b> 이(가) **특기** `<trait>::trait::</trait>을(를) **획득**했습니다.` |

- **근거**: 원문(EN) `unlocked the speciality <trait>` = 선술집 직원의 **'전문 분야(특기)' 습득** 알림이다.
  한국어판은 이를 **요리('특선 요리')** 로 오역하고, unlock을 **'해제'** 로 옮겨 **이중 오역**이었다.
  - 같은 그룹의 `<t id="specialities"><b>전문 분야</b></t>`, `<t id="speciality_one">특선 요리는 한 가지만 제공할 수 있습니다</t>` 등에서 "특선 요리"는 **요리 카테고리**를 가리키는 별개 용어다.
  - "특선 요리"(export_ko.xml 8곳: `CookSpecialty`, `NotifyTavern*`, `<Specialty><name>특선 요리</name></Specialty>` 등)는 **정상 사용**이므로 그대로 두고, **이 알림 노드만** 교정했다.
- 타 언어 대조: `texts_zh.xml` "解锁了专长", `texts_ru/pl/es/de/pt-BR` 모두 "speciality 개방/습득" 의미 → '특기 획득'이 정답.
- **검증**: `gain_speciality` 노드에 `특기 <trait>::trait::</trait>을(를) 획득했습니다` 존재 + `특선 요리 <trait>` 잔존 0 → 통과.

---

## 6. ambiguous 2종 — 인게임 관찰로 표시명 확정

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

## 7. 엔진 위임 — 괄호형 표기 `이(가)/을(를)` 는 건드리지 않음

치환 지점(`::변수::`, `[Token]`, `<태그>`) 뒤에 오는 **괄호형** `이(가)`·`을(를)`·`은(는)`·`와(과)` 는
**게임이 런타임에 올바른 조사로 해소하는 표기**로 보고 **그대로 둔다**. (v2/v3 모두 미접촉)

- 근거: 시로의 **공식 한국어(v148)** 자체가 이 표기를 광범위하게 쓴다.
  - 예: `::name::이(가) 죽었습니다.`, `::name1::와(과) ::name2::은(는) …`, `[FiefPlace_Throne]을(를) 건설합니다.`
- 반대로 **괄호 없는 조사**(`[DamageBonusPercent]이`)는 엔진이 해소하지 않아 그대로 노출된다 → 이것이 v2/v3의 **교정 대상**.
- v3의 [C]는 `[Token]` 뒤 괄호형도 **확정된 표시명 기준의 단일 조사로 환원**한다(위험 없음: 표시명 후보가 모두 동일 판정).

> 인게임 확인 항목: 괄호형이 실제로 조사로 해소되어 보이는지(리터럴 `(가)`/`(를)` 노출 없음) 육안 확인 권장.

---

## 8. 패치 규격 — JACKOB `xmlMerge`

- **패키지 포맷**: `JACKOB_WARTALES_MOD_V1` (zip 루트 = `manifest.json` + `patches/*.json` + `README.txt`)
- **오퍼레이션**: `xmlMerge` ×2

| entry (res.pak 내부 경로) | source | 방식 |
|---|---|---|
| `lang/export_ko.xml` | `patches/export_ko.json` | 시트+id 로 노드 통째 교체 |
| `lang/texts_ko.xml` | `patches/texts_ko.json` | xpath(`//t[@id='…']`) 로 노드 통째 교체 |

- **패치 포맷**: `JACKOB_XML_PATCH_V1`
- 런처의 `xmlMerge` 엔진은 `xpath` 있으면 `SelectSingleNode(xpath)` → `ReplaceChild`,
  없으면 `root > sheet[@name==sheet]` 안에서 자식 이름이 `id`인 노드를 `ReplaceChild`. → LauncherPatches.V030.cs

> **함정 1 — markup**: `texts_ko.xml` 에는 `<::color0::>…</::color0::>` 워테일즈 전용 마크업이 있다.
> 표준 XML 파서가 거부하므로 런처가 **마스킹 후 파싱·원복**해야 한다(정규식 `</?::[^<>]*::>`).
> **함정 2 — 중복 id**: 동일 노드명이 시트별로 존재(`BeltAccPushDistance`=item/skill, `MisanthropicTroop`=bonus/skill).
> `xmlMerge` 는 지정한 `sheet` 범위에서만 찾으므로 다른 시트는 안전.

생성기: work/_make_jackob_otrans_v3.py
산출물: mods_jackob/korean-fix.zip

---

## 9. 검증 (생성기 내부 자동 검증)

생성기는 다음을 자동 검증하며, 전부 통과해야 zip을 쓴다.

1. **export 조각 well-formed** — 409개 xml 조각 파싱 OK
2. **texts 조각 well-formed** — 16개 xml 조각 파싱 OK
3. **export 교체 시뮬레이션** — 바닐라에 순서대로 노드 치환 → 결과 문서 well-formed OK
   (시트별 대상 노드의 open/close 태그가 **정확히 1개씩**인지 확인 → 중복 차단)
4. **오역 잔존 = 1** — `부정적 특성 한 가지를 취소할 수 있습니다` 가 **DrinkMate(정상) 1건만** 남음
5. **조사 잔존 = 0** — 패치 결과물을 표시명 받침 기준으로 **재스캔**해 교정 누락 0
6. **texts 교체 시뮬레이션** — xpath 대상 치환 → 마크업 마스킹 후 well-formed OK
7. **texts 중복 id 대상 검증** — `[LMB] 주둔시키기`·`[LMB] 부대에 추가`(전역 툴팁)는 **그대로**, `counter_garnison` 그룹 노드는 **치환됨**
8. **gain_speciality 교정 검증** — `특기 … 획득했습니다` 존재 + `특선 요리 <trait>` 잔존 0

**실행 로그 (요약)**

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

**인게임 결과**: v3 적용 후 **정상 동작 확인**(사용자, 2026-12-02). 7.png(`받은 피해가`)·8.png(`치명타를`) 교정 확인.

---

## 10. 적용 / 롤백

### 필수 전제 — WTMM 마크업 마스킹 정규식 수정
v3는 `texts_ko.xml` 을 건드리므로, **마스킹 정규식이 `</?::[^<>]*::>`(여는/닫는 태그 모두)** 인 런처가 필요하다.
구 버전은 마스킹 정규식이 **여는 태그만** 처리(`<::[^<>]*::>`)해 닫는 `</::color0::>` 가 남고,
`XmlDocument.LoadXml` 이 `이름은 ':' 문자로 시작할 수 없습니다` 로 실패했다. 수정 위치: LauncherPatches.V030.cs

### 적용
- **실사용(인게임) 폴더**: WTMM / **빌드 공간**: 별도의 WTMM 사본
  - ⚠️ 재빌드 시 **두 곳 모두** exe를 갱신해야 인게임에 반영된다.
- WTMM 실행 → `한국어오역수정 v3` 체크 → **[변경 적용]** → 게임 실행.
- v2/`v1.2.0`이 설치돼 있으면 **먼저 Off/Uninstall** 후 v3 적용.
- 같은 파일명·버전으로 갱신한 경우 **한 번 Off → On** 해야 재적용된다.

### 인게임 확인 항목
- 7.png: 외로운 늑대 — `받은 피해가` (조사 `가`)
- 8.png: 민첩 — `치명타를` (조사 `를`)
- `[Inhalation]` → 흡입제가/흡입제를 · `[Lucky]` → 향상된 정밀도를
- 선술집 교대근무 보고서 — `특기 … 획득했습니다` (특선 요리 아님)
- 괄호형 표기(`::name::이(가)` 등)가 게임에서 **조사로 해소**되어 보이는지(리터럴 노출 없음)
- **상태: 정상 동작 확인**(2026-12-02) / 전역 조사 육안 대조 진행 중

### 롤백
- WTMM에서 모드 **Off** 또는 **Uninstall** → vanilla `export_ko.xml`·`texts_ko.xml` 복원(원본 res.pak 보존).

---

## 11. 변경 이력 (Changelog)

> 새 수정은 이 목록의 **맨 아래**에 날짜 오름차순(오래된 → 최신)으로 덧붙인다.
> (문서 상단에는 변경 블록을 끼워 넣지 않는다.)

### v1.0.0 (2026-11-24) — 최초 작성

*작성: 2026-11-24 — 한국어 오역 6건 "부정적 특성 제거" 문구의 원인(TM 오염) 규명 + 한/영/불 3종 대조 + JACKOB xmlMerge 패치 제작·검증. `BeltAccPushDistance`(등 받침대) 고유 설명 미번역 1건 번역 포함.*

### v1.2.0 (2026-12-01) — 감옥 포도주 설명 명확화 추가

*갱신: 2026-12-01 — item 시트 "등 받침대" 고유 설명 미번역 1건을 번역·추가하고, 기존 오역수정 모드와 통합·개명(`한국어오역수정`, id `local.ko-fix`). skill 시트 "감옥 포도주"(`S_Captured_7_2`) 설명 명확화 추가(v1.2.0, 원문이 개판이라 **오역 수정이 아닌 코드 기준 한국어 다듬기**). **인게임 확인: 정상 동작**(등 받침대 설명 한국어 표시 + 감옥 포도주 설명 정상 표시).*

### v2.0.0 (2026-12-02) — 붐민호 선별 + 전역 조사(이/가) 총망라

*작성: 2026-12-02 — 붐민호(BOOM) 패치를 EN 원문 기준으로 재판정하여, v1.2.0(8건) + 신규 개별 교정(43) + 전역 조사 교정(160 노드) + texts UI(15) 를 하나로 묶은 **v2 총망라판**(`local.ko-fix2`)을 제작·검증. WTMM 마크업 마스킹 정규식 버그(닫는 태그 미처리)를 함께 수정.*

### v3.0.0 (2026-12-02) — v3 총망라판 (자동 매핑 전면 재작성)

*작성: 2026-12-02 — v2의 하드코딩 조사 교정을 **토큰→표시명 자동 매핑**으로 전면 재작성한 **v3 총망라판**(`legbreaker.ko-fix3`). 7.png(`받은 피해이`)·8.png(`치명타을`)를 비롯해 **413곳/104 토큰** 조사를 교정하고 조사 잔존 0을 검증. `Inhalation`/`Lucky`는 인게임 관찰로 표시명 확정(보류 0). 상세 절차는 작업일지.md §13-67 참고.*

### v3.1.0 (2026-12-05) — 벨레리온 선수상·헥터 퀘스트 교정 (총 5개 노드)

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

### v3.2.0 (2026-12-06) — 선술집 교대근무 보고서 오역 수정 (texts 1개 노드)

선술집(Tavern) 교대근무 보고서 알림의 `gain_speciality` 오역 1건을 반영했다.

| 시트/노드 | 변경 전 | 변경 후 |
|---|---|---|
| texts/`gain_speciality` | `특선 요리 <trait>::trait::</trait>을(를) **해제**했습니다` | `특기 <trait>::trait::</trait>을(를) **획득**했습니다` |

- **근거**: 원문(EN) `unlocked the speciality <trait>` = 선술집 직원의 **'전문 분야(특기)' 습득** 알림.
  한국어판은 이를 요리('특선 요리')로 오역하고 unlock을 '해제'로 옮겨 **이중 오역**이었다.
  '특선 요리'(요리 카테고리)는 export_ko.xml 8곳에서 정상 사용되는 별개 용어이므로 그대로 두고, **이 알림 노드만** 교정했다.
- 검증: `특기 … 획득했습니다` 존재 + `특선 요리 <trait>` 잔존 0 → **통과**. (texts 노드 15 → **16**)
