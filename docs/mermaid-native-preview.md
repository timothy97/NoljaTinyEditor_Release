# Mermaid 네이티브 미리보기 가이드 (Mermaid 12.4.1 기준)

NoljaTinyEditor의 Markdown 미리보기 팩은 외부 브라우저(WebView)·Node.js·네트워크 연결 없이 **순수 C 네이티브 엔진**으로 `mermaid` 코드 블록을 직접 그립니다.  
**분할 보기**에서 저장 전 편집 내용을 즉시 확인할 수 있으며, **파일 → HTML로 내보내기** 시 도식과 스타일을 **독립 SVG**로 포함하므로 HTML 파일만 공유해도 수신자가 오프라인에서 동일하게 볼 수 있습니다.

> 공식 문법 비교 기준: **Mermaid v12.4.1** ([공식 릴리스](https://github.com/mermaid-js/mermaid/releases/tag/mermaid%4012.4.1))  
> 전체 25종 예제 모음 파일: [docs/sample/mermaid-showcase.md](https://github.com/timothy97/NoljaTinyEditor/blob/main/docs/sample/mermaid-showcase.md)

---

## 주요 화면 미리보기

### 1. Flowchart · 확장 도형 · 스타일 (분할 보기)
![Flowchart 분할 보기 및 확장 도형](screenshots/mermaid_flowchart_split.jpg)

### 2. Sequence · State · Class · ER (설계 다이어그램)
![Sequence 다이어그램](screenshots/mermaid_sequence.jpg)
![State v2 다이어그램](screenshots/mermaid_state.jpg)
![Class 및 ER 다이어그램](screenshots/mermaid_class_er.jpg)

### 3. XY Chart · Pie(Donut) · Quadrant · Gantt · Timeline
![XY Chart 및 Pie 도넛 차트](screenshots/mermaid_charts_xy_pie.jpg)
![Gantt 및 Timeline](screenshots/mermaid_gantt_timeline.jpg)
![Quadrant 차트](screenshots/mermaid_quadrant_journey.jpg)

### 4. C4 · Block · GitGraph · Mindmap · Kanban · Ishikawa
![C4 및 Block 다이어그램](screenshots/mermaid_arch_c4_block.jpg)
![Block 및 GitGraph](screenshots/mermaid_block_git.jpg)
![Mindmap](screenshots/mermaid_mindmap.jpg)
![Kanban 및 Ishikawa](screenshots/mermaid_workflow_extra.jpg)

### 5. Sankey · Treemap · Agentflow · Requirement (다크 모드)
![Sankey 및 Treemap 다크 모드](screenshots/mermaid_modern_dark.jpg)
![Agentflow 및 Requirement 다크 모드](screenshots/mermaid_mindmap_agent_dark.jpg)

---

## 지원 다이어그램 · 차트 25종 요약 (Mermaid 12.4.1 기준)

공식 Mermaid 12.4.1의 안정화 다이어그램을 중심으로 **25종**을 네이티브 지원합니다. (공식 Beta 전용 실험 다이어그램 `swimlane-beta`, `usecase-beta`, `architecture-beta`, `radar-beta`, `venn-beta`, `wardley-beta`, `cynefin-beta`, `treeView-beta`, `railroad-beta`는 제외)

| 분류 | 헤더(키워드) | 주요 지원 기능 |
|---|---|---|
| **순서도** | `flowchart`, `graph` | 방향(`TB`/`LR`/`RL`/`BT`), 중첩/접힌 `subgraph`, 확장 도형 53종(`@{ shape: ... }`), 곡선/애니메이션 엣지, 단계 배지/HTML 재생, 안전 `click` 링크, 인라인/문서 상대 PNG, `localIcons`/`localIconPack`, `classDef`/`style`/`linkStyle`, 로컬 CSS |
| **시퀀스** | `sequenceDiagram` | `participant`/`actor`/`box`/`create`/`destroy`, 활성 구간(`+`/`-`), 다양한 화살표, `alt`/`loop`/`par`/`opt`/`critical`/`break`/`rect`, `Note`, `autonumber` |
| **ZenUML** | `zenuml` | 메서드 호출 구문, `if`/`else`/`while`/`opt`/`par`/`try`/`catch`/`finally`, `@Actor`/`@Boundary`/`@Database`, `new`/`return` |
| **상태도** | `stateDiagram`, `stateDiagram-v2` | 시작/종료(`[*]`), 복합·병렬 상태(`--`), 의사 상태(`<<choice>>`, `<<fork>>`, `<<join>>`), 노트, `classDef` |
| **클래스** | `classDiagram`, `classDiagram-v2` | 가시성·분류자·제네릭(`~T~`), 스테레오타입, 관계·다중성, 중첩/점 표기 `namespace`, `note`, 11개 테마 |
| **ER 모델** | `erDiagram` | 한글 별칭·Markdown 라벨, `PK`/`FK`/`UK` 및 주석, 식별(`--`)/비식별(`..`) 카디널리티, `direction`, `subgraph`, `classDef` |
| **간트** | `gantt` | `dateFormat`/`axisFormat`/`tickInterval`, `excludes`/`includes`, `done`/`active`/`crit`/`milestone`/`vert`, 다중 `after`/`until`, `compact` 모드, `topAxis` |
| **파이** | `pie` | `showData`, 시계 방향, `donutHole`, `legendPosition`, `textPosition`, 포인터 hover 강조, 11개 테마 |
| **사용자 여정** | `journey` | `section`, 작업별 만족도(소수 지원), 참여자 색상 점·범례 |
| **타임라인** | `timeline` | `LR`/`TD` 방향, `section`, 시기별 다중 이벤트, 11개 테마 |
| **사분면** | `quadrantChart` | 축 방향, 4사분면 이름, `[x, y]` 좌표 점, 개별 반경/색상, `classDef` |
| **XY 차트** | `xychart`, `xychart-beta` | `vertical`/`horizontal`, 범주·수치 축, `bar`/`line` 계열, `showDataLabel`, 11개 테마 + 팔레트 |
| **패킷** | `packet`, `packet-beta` | 비트 범위(`0-3:`)·상대 길이(`+4:`), `bitsPerRow`, `showBits`, `bitOrder` |
| **칸반** | `kanban` | 열·카드 들여쓰기, `ticket`/`assigned`/`priority` 메타데이터, HTML 티켓 링크, 11개 테마 |
| **요구사항** | `requirementDiagram` | 6종 요구사항, `element`, 7종 관계, `direction`, `classDef` |
| **마인드맵** | `mindmap` | 들여쓰기 계층, 6종 도형, `colorBy: depth`, `padding`, `::icon(...)`, Markdown 레이블 |
| **블록** | `block`, `block-beta` | `columns`, 열 병합(`:N`), `space`, 중첩 `block`, 방향 화살표 블록, 연결선 |
| **C4 아키텍처** | `C4Context`, `C4Container`, `C4Component`, `C4Dynamic`, `C4Deployment` | 요소·중첩 경계(`Enterprise_Boundary`, `System_Boundary`), `Rel`/`BiRel`, `UpdateElementStyle`/`UpdateRelStyle` |
| **GitGraph** | `gitGraph` | `LR`/`TB`/`BT` 방향, `branch`, `commit`(`NORMAL`/`REVERSE`/`HIGHLIGHT`, `tag`), `checkout`/`switch`, `merge`, `cherry-pick` |
| **Sankey** | `sankey`, `sankey-beta` | CSV 유량 입력, `prefix`/`suffix`, `nodeAlignment`, `linkColor`(`gradient` 등), `nodeColors`, 11개 테마 |
| **Treemap** | `treemap`, `treemap-beta` | 계층·수치 면적, `valueFormat`, `classDef`/`:::`, 11개 테마 |
| **Ishikawa** | `ishikawa`, `ishikawa-beta` | 들여쓰기 기반 특성요인도(생선뼈) 원인 계층 |
| **Event Modeling** | `eventmodeling` | `tf`/`rf`/`resetframe`, `ui`/`cmd`/`evt`/`rmo`/`pcr`, 인과 연결(`->>`), `entity`, `gwt`, `data` |
| **Agentflow** | `agentflow`, `agentflow-beta` | 에이전트 노드(`input`, `task`, `tool`, `decision`, `action`, `refdoc`), `flow`/`global`, 접힌 그룹, `connector`, `look: neo` |
| **Info** | `info`, `showInfo` | 내장 호환 기준 버전(`v12.4.1`) 및 진단 카드 표시 |

---

## 공통 설정 및 편의 기능

### 테마 · 외관(`look`) · 배치(`layout`)
YAML Frontmatter(`--- ... ---`)로 다이어그램별 스타일과 배치를 지정할 수 있습니다.

- **테마 프리셋 11종**: `default`, `base`, `dark`, `forest`, `neutral`, `neo`, `neo-dark`, `redux`, `redux-dark`, `redux-color`, `redux-dark-color`
- **배치 엔진(`layout`)**: `dagre`, `elk`, `grid` (다이어그램 지원 범위 내 적용)
- **외관(`look`)**: `classic`, `neo`, `handDrawn` (지원 다이어그램별 적용)
- **물결 펜스 및 레거시 펜스**: ```` ```mermaid ```` 외에도 `~~~mermaid`, 레거시 ```` ```flow ````, ```` ```sequence ```` 펜스를 지원합니다.

### 화면 컨트롤 · 이미지 복사 · 안티앨리어싱
- **개별 다이어그램 툴바**: 각 다이어그램 상단에서 **맞춤 / 1:1 / 확대·축소(`-`/`+`) / 원본(코드 전환) / 이미지(클립보드 복사) / 복사(원문 복사)**를 바로 실행할 수 있습니다.
- **화면 안티앨리어싱 설정**: **서식 → Mermaid 다이어그램 안티앨리어싱**으로 선·도형 안티앨리어싱을 켜거나 끌 수 있습니다(기본값: 켜짐).

---

## 주요 다이어그램 상세 문법

### 흐름도 (`flowchart` / `graph`)
흐름도 `graph`·`flowchart`에서는 방향, 노드·연결선, 중첩 서브그래프를 표시합니다. `classDef`, `class`, `:::`, `style`, `linkStyle`로 노드와 연결선의 지원 속성을 지정할 수 있습니다. `linkStyle`의 번호는 연결선 선언 순서대로 0부터 시작하며, 쉼표로 여러 번호를 적거나 `default`를 쓸 수 있습니다.

블록의 YAML 설정에서 `theme: base`와 `themeVariables`의 `primaryColor`, `primaryBorderColor`, `primaryTextColor`, `lineColor`를 사용할 수 있습니다.

#### 확장 문법 (도형 · 곡선 · 애니메이션 · 단계 재생 · 이미지 · 클릭 링크)
- **확장 도형 53종**: `@{ shape: sl-rect, label: "현장 입력" }`처럼 정적 도형과 라벨을 지정할 수 있습니다.
- **연결선 ID · 곡선 · 애니메이션**: `route@-->`로 ID를 붙이고 `route@{ curve: natural }`로 곡선을 지정하거나, `route@{ animation: slow }`(50초) / `animation: fast` · `animate: true`(20초)로 내보낸 HTML에서 점선 이동 애니메이션을 재생할 수 있습니다. 클래스에서도 `animation:dash 25s linear infinite` / `animation:none`을 지원합니다.
- **단계 배지 및 HTML 재생**: `route@{ step: 1 }`과 `config.flowchart.stepNumbers: true`로 단계 번호 배지를 표시하고, `stepDuration` 설정으로 내보낸 HTML에서 단계별 하이라이트를 순차 재생할 수 있습니다.
- **인라인 · 문서 상대 PNG**: `img`에 `data:image/png;base64,…`(한 변 512px, 12KiB 이하, 도표당 최대 8장) 또는 문서 폴더/하위 폴더의 상대 경로 PNG(`img: "./자료/장면.png"`)를 지정할 수 있으며, 내보낸 HTML에도 자동 포함됩니다.
- **문서 내 로컬 아이콘**: `config.flowchart.localIcons` 또는 제한된 `config.flowchart.localIconPack`으로 24×24 닫힌 윤곽이나 최대 4개 path 아이콘을 등록해 `A@{ icon: "local:triangle", form: "circle" }`처럼 사용할 수 있습니다.
- **접힌 서브그래프 및 안전 `click` 링크**: `그룹ID@{ view: collapsed }`로 그룹을 접고, `click A "https://example.com" "설명" _blank`로 안전 URL(`https://`, `http://`, `mailto:`, `#anchor`)을 연결할 수 있습니다(`javascript:` 등은 보안상 차단 및 안내).

### 사용자 여정 (`journey`)
`journey`에서 `section`으로 작업을 묶고 각 작업에 만족도(소수 지원)와 참여자를 지정합니다. 참여자 범례는 이름순으로 표시되며 작업별 참여자 색상 점이 유지됩니다.

````markdown
```mermaid
journey
    title 주문 여정
    section 준비
      주문 확인: 4.5: 고객, 직원
      결제: 3: 고객
    section 수령
      상품 수령: 5: 고객
```
````

### 타임라인 (`timeline`)
`timeline`에서 시기와 이벤트를 순서대로 적고 `section`으로 묶을 수 있습니다. `timeline TD`는 시기를 세로로 배치하며, `: 이벤트`를 추가해 같은 시기에 여러 이벤트를 표시합니다. 11개 테마 프리셋 및 `cScale0`~`cScale11`, `disableMulticolor`를 지원합니다.

````markdown
```mermaid
timeline
    title 출시 일정
    section 준비
      1월 : 요구사항 검토
          : 설계 확정
    section 출시
      2월 : 배포
```
````

### 사분면 차트 (`quadrantChart`)
`quadrantChart`에서 축의 양끝과 네 사분면에 이름을 붙이고, 각 점의 좌표를 `0`~`1` 범위로 지정합니다. 점마다 색상·반경을 지정하거나 `classDef`로 스타일을 공유할 수 있습니다.

````markdown
```mermaid
quadrantChart
    title 개선 과제
    x-axis 낮은 효과 --> 높은 효과
    y-axis 적은 노력 --> 많은 노력
    quadrant-1 계획
    quadrant-2 검토
    quadrant-3 보류
    quadrant-4 우선
    자동화: [0.8, 0.3]
    표준화: [0.6, 0.5]
```
````

### XY 차트 (`xychart` / `xychart-beta`)
`xychart`에서 범주 또는 수치 축을 지정하고 `bar`와 `line` 계열을 함께 표시할 수 있습니다. 11개 테마 프리셋과 `themeVariables.xyChart`(`plotColorPalette` 등)를 지원합니다.

````markdown
```mermaid
xychart
    title 생산 추이
    x-axis [월, 화, 수]
    y-axis 수량 0 --> 10
    bar "생산" [4, 6, 8]
    line "목표" [5, 7, 9]
```
````

### 패킷 다이어그램 (`packet` / `packet-beta`)
`packet`에서 비트 위치 또는 상대 길이와 필드 이름을 지정합니다. 긴 필드는 여러 행으로 나뉘며 `bitsPerRow`, `showBits`, `bitOrder` 설정을 지원합니다.

````markdown
```mermaid
packet
    0-3: "버전"
    4-7: "종류"
    8-15: "길이"
```
````

### 칸반 (`kanban`)
`kanban`에서 들여쓰기로 열과 카드를 구성하고, 카드 메타데이터로 담당자·티켓·우선순위를 표시합니다. 설정된 HTTP/HTTPS 티켓 주소는 내보낸 HTML에서 클릭할 수 있습니다.

````markdown
```mermaid
kanban
    todo[할 일]
        review[설계 검토]@{ assigned: "민수", priority: "High" }
    done[완료]
        plan[일정 확정]
```
````

### 요구사항 다이어그램 (`requirementDiagram`)
`requirementDiagram`에서 요구사항과 요소를 선언하고 `contains`, `satisfies`, `verifies` 등 7종 관계로 연결합니다.

````markdown
```mermaid
requirementDiagram
    requirement safety {
        id: 1
        text: 안전 조건 확인
        risk: high
        verifymethod: test
    }
    element testBench {
        type: 검사 장치
    }
    testBench - verifies -> safety
```
````

### 마인드맵 (`mindmap`)
`mindmap`에서 들여쓰기로 부모-자식 계층을 지정하고, 괄호로 노드 모양(`(())`, `[]`, `()`, `)(`, `))((`, `{{}}`)과 `colorBy: depth`, Markdown 레이블을 사용할 수 있습니다.

````markdown
```mermaid
mindmap
  root((출시 준비))
    개발
      기능 구현
      검증
    운영
      배포
```
````

### 블록 다이어그램 (`block` / `block-beta`)
`block`에서 열 수(`columns`)와 블록 너비(`:N`), 복합 블록, 방향 화살표 블록을 지정하고 연결선과 스타일을 추가할 수 있습니다.

````markdown
```mermaid
block
    columns 2
    input[입력] process[처리]
    input --> process
```
````

### C4 다이어그램 (`C4Context` ~ `C4Deployment`)
`C4Context`, `C4Container`, `C4Component`, `C4Dynamic`, `C4Deployment`에서 요소와 중첩 경계를 선언하고 `Rel`·`BiRel` 관계로 연결합니다. `config.c4`와 `UpdateElementStyle`, `UpdateRelStyle`을 지원합니다.

````markdown
```mermaid
C4Context
    Person(user, "사용자")
    System(service, "주문 서비스")
    Rel(user, service, "주문")
```
````

### GitGraph (`gitGraph`)
`gitGraph`에서 커밋과 브랜치를 만들고 `checkout`/`switch`, `merge`, `cherry-pick`, `tag`, `type`으로 이력을 표현합니다.

````markdown
```mermaid
gitGraph
    commit id: "시작"
    branch feature
    checkout feature
    commit id: "구현"
    checkout main
    merge feature
```
````

### Sankey 다이어그램 (`sankey` / `sankey-beta`)
`sankey`에서 출발 노드, 도착 노드와 유량을 CSV 행으로 지정합니다. `config.sankey.nodeColors`, `linkColor`(`gradient` 포함), 11개 테마 프리셋을 지원합니다.

````markdown
```mermaid
sankey
입고,검사,10
검사,출하,8
검사,재작업,2
```
````

### Treemap (`treemap` / `treemap-beta`)
`treemap`에서 중첩 구간과 각 항목의 값을 지정하면 값에 비례해 사각형 면적이 배치됩니다. `classDef`/`:::`와 11개 테마 프리셋을 지원합니다.

````markdown
```mermaid
treemap
    "운영"
        "설비": 60
        "자재": 40
```
````

### Ishikawa 다이어그램 (`ishikawa` / `ishikawa-beta`)
`ishikawa`에서 첫 줄에 결과를 적고 들여쓰기로 원인과 하위 원인을 특성요인도(생선뼈)로 구성합니다.

````markdown
```mermaid
ishikawa
검사 지연
    설비
        준비 시간
    작업
        승인 대기
```
````

### Event Modeling (`eventmodeling`)
`eventmodeling`에서 타임프레임(`tf`/`rf`/`resetframe`)의 UI·명령·이벤트·읽기 모델·프로세서와 인과 연결(`->>`), `entity`, `gwt`, `data` 블록을 표현합니다.

````markdown
```mermaid
eventmodeling
entity OrderState
tf 01 ui CartScreen
tf 02 cmd AddItem
tf 03 evt ItemAdded
tf 04 rmo CartSummary ->> 03
```
````

### Agentflow (`agentflow` / `agentflow-beta`)
`agentflow`에서 에이전트 전용 노드 모양(`input`, `task`, `tool`, `decision`, `action`, `refdoc`), `flow`/`global` 중첩, 접힌 그룹, `connector`, 엣지 애니메이션, `look: neo`를 지원합니다.

````markdown
```mermaid
---
config:
  look: neo
  theme: redux
---
agentflow LR
    req["사용자 질의"]@{ shape: input }
    plan["작업 계획"]@{ shape: task }
    reply["답변"]@{ shape: action }
    req --> plan --> reply
```
````

### 클래스 다이어그램 (`classDiagram` / `classDiagram-v2`)
`direction TB/BT/LR/RL`, 식별자·표시 이름, 필드·메서드 구획, 제네릭, 스테레오타입, 관계선 및 다중성, 중첩/점 표기 `namespace`, `note`와 `note for`, `classDef`/`style`, 11개 테마 프리셋을 지원합니다.

````markdown
```mermaid
classDiagram-v2
    direction LR
    class Device["검사 장치"]:::device
    class Reader <<interface>> {
        +read()
    }
    Device "1" ..> "1" Reader : 검사 요청
    note for Reader "준비 확인<br>검사 시작"
    classDef device fill:#ffebbc,stroke:#805225
```
````

### ER 다이어그램 (`erDiagram`)
엔터티·한글 별칭, 속성 타입과 키(`PK`·`FK`·`UK`), 속성 주석, 양끝 카디널리티, 식별(`--`)/비식별(`..`) 관계, `direction`, 중첩 `subgraph`, `classDef`/`style`을 지원합니다.

````markdown
```mermaid
erDiagram
    direction LR
    Customer["고객"]:::focus {
        int customer_id PK "고객 식별자"
        string? nickname
    }
    Order["주문"] {
        int order_id PK
        int customer_id FK
    }
    Customer ||--o{ Order : "주문 등록"
    classDef focus fill:#eef4ff,stroke:#4068b0
```
````

### 파이 차트 (`pie`)
`pie showData`로 범례에 원래 값을 함께 표시하고, `config.pie`의 `donutHole`, `legendPosition`, `textPosition`, `highlightSlice`를 설정할 수 있습니다. 미리보기와 HTML에서 포인터 hover 강조를 지원합니다.

````markdown
```mermaid
---
config:
  pie:
    donutHole: 0.35
    legendPosition: top
---
pie showData
    title 검토 현황
    "대기" : 2
    "완료" : 6
```
````

### 간트 차트 (`gantt`)
`section`, `after`/`until` 의존성, `excludes`/`includes`, `milestone`/`vert`, `axisFormat`/`tickInterval`, `topAxis`, `displayMode: compact`, 11개 테마 프리셋을 지원합니다.

````markdown
```mermaid
gantt
    title 출시 일정
    dateFormat YYYY-MM-DD
    excludes weekends
    todayMarker off
    section 검토
    준비 : prep, 2026-12-07, 2d
    검토 : review, after prep, 1d
    확정 : milestone, approval, after review, 0d
```
````

### 상태 다이어그램 (`stateDiagram` / `stateDiagram-v2`)
범위별 시작·종료(`[*]`), 복합 상태, `--` 병렬 영역, `<<choice>>`/`<<fork>>`/`<<join>>`, 한 줄/여러 줄 노트, `classDef`를 지원합니다.

````markdown
```mermaid
stateDiagram-v2
    direction LR
    state "대기" as Idle
    state "검사 단계" as Inspection {
        direction TB
        [*] --> Measure
        Measure --> [*] : 측정 완료
    }
    state "완료" as Done
    [*] --> Idle
    Idle --> Inspection : 검사 시작
    Inspection --> Done
    Done --> [*]
```
````

### 시퀀스 다이어그램 (`sequenceDiagram`)
`participant`/`actor`/`box`/`create`/`destroy`, 활성 구간(`+`/`-`), 화살표(`->`, `-->`, `->>`, `-->>`, `-x`, `-)`), 제어 블록(`alt`/`else`, `loop`, `par`/`and`, `critical`/`option`, `opt`, `break`, `rect`), `Note`, `autonumber`를 지원합니다.

````markdown
```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant API as 주문 API
    User->>+API: 주문 요청
    alt 재고 있음
        API-->>User: 주문 완료
    else 재고 없음
        API-->>User: 예약 안내
    end
    deactivate API
    Note over User,API: 주문 번호 기록
```
````

### Info 버전 진단 · ZenUML
- **`info` / `showInfo`**: 내장 Mermaid 호환 기준인 `v12.4.1` 정보 카드를 표시합니다.
- **`zenuml`**: 공식 어댑터 동작과 동일하게 Mermaid `theme`/`look`의 영향을 받지 않고 편집기 밝기에 맞춘 네이티브 팔레트로 표시됩니다.

---

## 로컬 CSS 선택과 다시 불러오기 (흐름도 전용)

1. **서식 → Mermaid CSS → Mermaid CSS 선택…**에서 로컬 UTF-8 `.css` 파일 하나를 지정합니다. 선택한 스타일이 열린 Markdown 흐름도에 적용되고 해당 경로는 재시작 후에도 유지됩니다.
2. 파일을 수정하거나 교체한 뒤 **Mermaid CSS 다시 불러오기**를 실행합니다.
3. 로컬 CSS를 해제하려면 **Mermaid CSS 기본값으로 복귀**를 실행합니다. (`Ctrl+Shift+P` 명령 팔레트에서도 실행 가능)

| 속성 | 적용 대상과 선택자 | 값 |
| --- | --- | --- |
| `fill` | 노드 내부 `.node`, `.node.<클래스명>` | `#RGB` 또는 `#RRGGBB` (및 `var(...)`, `opacity` 지원) |
| `stroke` | 노드 테두리 `.node`, `.node.<클래스명>` 및 연결선 `.flowchart-link` | `#RGB` 또는 `#RRGGBB` |
| `stroke-width` | 노드 테두리 및 연결선 `.flowchart-link` | `1px`~`6px` 정수/소수 |
| `stroke-dasharray` | 연결선 `.flowchart-link` | `none` 또는 `6px 3px` 등 길이 쌍 1~4개 (`1px`~`32px`) |
| `color` | 노드·연결선 라벨 `.nodeLabel`, `.edgeLabel` | `#RGB` 또는 `#RRGGBB` |
| `font-size` | 노드·연결선 라벨 `.nodeLabel`, `.edgeLabel` | `8px`~`32px` |

스타일 우선순위는 낮은 순서부터 **팩 기본값과 테마 → 로컬 CSS → `classDef` → 개별 `style`·`linkStyle`**입니다.

---

## 오류와 입력 한도

- **로컬 CSS 파일**: 최대 **64 KiB · 256개 규칙**까지 처리합니다. `@import`, `url()`, `@font-face` 등 외부 자원 로딩은 차단되며, 문법 오류가 있는 파일을 다시 불러오면 마지막으로 적용한 정상 스타일을 유지합니다.
- **다이어그램 블록 한도**: 한 블록당 노드 128개, 연결선 256개, 입력 4,096줄, UTF-8 원문 256 KiB까지 처리합니다(ER은 그룹 포함 노드 128개, 속성 1,024개, 그룹 32개, 중첩 16단계). 한도를 초과하거나 문법 오류가 있는 블록은 사유와 원문을 표시하고 인접 블록은 계속 렌더링합니다.
