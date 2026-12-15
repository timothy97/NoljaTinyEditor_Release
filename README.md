# NoljaTinyEditor

**초경량 코어 `.exe`(약 850 KiB) · 대용량 파일 편집 · 서명형 모듈러 미리보기 팩**

외부 런타임(.NET, Electron, WebView, CRT 등) 없이 **순수 Win32 API와 C**만으로 제작된 초경량 Windows용 **텍스트 · 코드 · Hex 에디터**입니다.  
Markdown(Mermaid 25종 · LaTeX 수식) · JSONL/NDJSON · XML/YAML/TOML · CSV/TSV · JSON · 이미지/SVG · SQLite · ZIP/JAR/APK · Excel XLSX 미리보기 뷰어는 외부 팩(`previews/<id>/`)으로 분리되어 필요할 때만 검증·지연 로드됩니다. 공식 배포 팩은 RSA-2048 서명을 사용합니다.

| 핵심 강점 | 상세 내용 |
| :--- | :--- |
| **경량 코어 + 모듈러 배포** | 본체만 포함한 `base`, 기본 4팩을 포함한 `standard`, 전체 팩을 포함한 `full`, 필요한 기능만 골라 받는 **개별 팩(`pack-<id>`)**으로 구성 |
| **실행 파일 크기** | v1.2.4 x64 본체 약 850 KiB |
| **메모리 관리** | 미리보기 팩을 필요할 때 불러오고 비활성 탭의 메모리를 단계적으로 정리합니다. |
| **대용량 파일 편집** | 4 MiB 슬라이딩 메모리 매핑과 Piece Table로 원본을 읽고 변경 내용을 별도로 관리합니다. 변환이 필요 없는 UTF-8 텍스트는 4 MiB부터 매핑할 수 있습니다. |
| **오프라인 완결형 렌더링** | Mermaid 25종 다이어그램과 LaTeX 수식을 브라우저·네트워크 없이 네이티브로 렌더링하고 오프라인 독립 SVG HTML로 내보내기 |

> **실행 파일 다운로드**: [NoljaTinyEditor_Release (GitHub Releases)](https://github.com/timothy97/NoljaTinyEditor_Release/releases/latest)

---

## v1.2.4 주요 변경 사항

- 언어별 코드 폴딩, 모든 파일 저장, 메뉴 아이콘과 사용자 지정 툴바를 추가했습니다.
- SQLite에서 자동완성과 함께 읽기 전용 SELECT를 실행하고, 무한 스크롤로 행을 조회하거나 ERD와 DDL을 확인할 수 있습니다.
- ZIP·JAR·APK 내부 파일과 Excel 통합 문서를 미리 볼 수 있습니다.
- 전체판에는 [터미널](docs/terminal-pack.md)과 [통신](docs/comm-pack.md)이 포함됩니다. 기존 사용자는 새 팩을 개별 ZIP으로 추가할 수 있습니다.
- Markdown 수식과 이미지 로딩, 검색 성능을 개선하고 비활성 탭 절전을 추가했습니다.

[버그 수정과 설치 방법을 포함한 전체 변경 내역](docs/history.md)

---

## 화면 미리보기

### Markdown 편집 · 실시간 미리보기 · 목차
![Markdown 분할 보기와 목차](docs/screenshots/markdown_split_outline.jpg)

### Markdown 미리보기 전용 (다크 모드)
![Markdown 다크 미리보기](docs/screenshots/markdown_preview_dark.jpg)

### JSONL / NDJSON 구조화 로그 미리보기 팩
![JSONL 분할 보기와 중첩 JSON/스택 트레이스 펼침](docs/screenshots/jsonl_preview.jpg)

### XML / YAML / TOML 설정 트리 미리보기 팩
![XML 구조 트리 및 네임스페이스/속성 미리보기](docs/screenshots/config_preview.jpg)
![YAML 앵커·별칭·병합 및 덮어씀 표시 트리](docs/screenshots/config_yaml_preview.jpg)

### 코드 구문 강조와 다중 탭
![C 코드 구문 강조와 다중 탭](docs/screenshots/code_tabs.jpg)

### Hex 편집기 · 데이터 인스펙터 · PE 구조체 오버레이
![Hex 보기와 PE 구조체 인스펙터](docs/screenshots/hex_inspector.jpg)

### JSON 분할 보기 · 트리 탐색
![JSON 분할 보기와 트리 탐색](docs/screenshots/json_tree.jpg)

### CSV 분할 보기 · 테이블 탐색 · 다중 행 선택 · 행 복사
![CSV 분할 보기와 테이블 미리보기](docs/screenshots/csv_preview.jpg)

### 선택형 SQLite 미리보기 팩
![SQLite 데이터베이스 테이블 및 행 미리보기](docs/screenshots/sqlite_preview.jpg)

### 이미지 뷰어 & SVG 실시간 벡터 미리보기
![이미지 뷰어 다크 모드](docs/screenshots/image_viewer.jpg)
![SVG 분할 보기와 벡터 미리보기](docs/screenshots/svg_viewer.jpg)

---

## 미리보기 팩 별도 배포 구성 (`base` · `standard` · `full` · 개별 팩)

기본 실행 파일(`NoljaTinyEditor.exe`)은 텍스트·코드·Hex 편집에만 집중하며, 모든 리치 미리보기는 **서명된 외부 팩(`previews/<pack-id>/`)**으로 동작합니다. 필요에 따라 아래 배포본을 선택해 사용할 수 있습니다.

### 현재 소스에서 생성하는 배포 아카이브 구성

| 배포 아카이브 | 포함 구성 | 권장 대상 |
|---|---|---|
| **`NoljaTinyEditor-base.zip`** | 경량 코어(`NoljaTinyEditor.exe`, `lang/ko.ini`)만 포함 | 순수 텍스트·대용량 로그·소스 코드·Hex 편집 전용 |
| **`NoljaTinyEditor-standard.zip`** | 코어 + 기본 미리보기 팩 4종 (`markdown`, `csv`, `json`, `image`) | 일반적인 문서·데이터·이미지 작업 사용자 |
| **`NoljaTinyEditor-full.zip`** | 코어 + 미리보기 9종(`standard`의 4종과 `sqlite`, `jsonl`, `config`, `archive`, `xlsx`) + [터미널](docs/terminal-pack.md)과 [통신](docs/comm-pack.md) 도구 | 미리보기와 두 하단 도구를 한 번에 설치할 때 |
| **`NoljaTinyEditor-pack-<id>.zip`** | 개별 미리보기 팩 1종 (`previews/<id>/` 폴더) | 원하는 미리보기만 추가·제거할 때 |
| **`NoljaTinyEditor-pack-terminal.zip`**, **`NoljaTinyEditor-pack-comm.zip`** | 각각 `tools/terminal/`, `tools/comm/` 아래에 서명된 도구 한 종류 | `base` 또는 `standard`에 필요한 도구만 추가할 때 |

### 지원 미리보기 팩 목록

| 팩 ID | 번들 | 지원 형식 | 주요 기능 |
|---|---|---|---|
| `markdown` | `standard` | `.md`, `.markdown`, `.mdown`, `.mkd` | CommonMark 0.31.2 + GFM, **Mermaid 25종**, **LaTeX 수식**, HTML/PDF 내보내기 |
| `csv` | `standard` | `.csv`, `.tsv` | 수백 MB 희소 인덱스, 구분자 전환, 정렬/필터, 다중 행 선택(`Shift`/`Ctrl`), 행/셀 복사, 편집 커서 동기화 |
| `json` | `standard` | `.json`, `.jsonc`, `.json5` | 접이식 트리, `$.경로[*]` 필터, 미니맵, JSONPath/값 복사, 대용량 희소 인덱스 |
| `image` | `standard` | `.png`, `.jpg`, `.gif`, `.bmp`, `.webp`, `.tif`, `.avif`, `.svg` 등 | 확대/축소(`Fit`/`1:1`), 투명 체커보드, 멀티프레임, SVG 실시간 분할 미리보기 |
| `sqlite` | `full` / 개별 | `.db`, `.sqlite`, `.sqlite3`, `.db3` | 읽기 전용 테이블/행 조회, WAL 지원, 행 필터·이어 검색, 셀/행 복사, 무한 스크롤, SELECT 자동완성, ERD·DDL |
| `jsonl` | `full` / 개별 | `.jsonl`, `.ndjson` | 시간·레벨·메시지 열, 레벨/시간대/`key:value` 필터, 중첩 JSON 및 스택 트레이스 펼침, 원본 줄 이동 |
| `config` | `full` / 개별 | `.xml`, `.xaml`, `.csproj`, `.config`, `.xsd`, `.xsl`, `.xslt`, `.yaml`, `.yml`, `.toml` | XML 속성/네임스페이스, YAML 앵커(`&`)/별칭(`*`)/병합(`<<`), TOML 경로 탐색, 경로/값 복사, 대용량 XML 비동기 파싱 |
| `archive` | `full` / 개별 | `.zip`, `.jar`, `.apk` | 압축을 풀지 않고 경로 검색, 선택 항목 열기와 목록 복귀 |
| `xlsx` | `full` / 개별 | `.xlsx` | 읽기 전용 시트 전환, 첫 행 고정, 검색·필터 및 사각 영역 TSV 복사 |

`archive`는 선택한 항목을 설치된 미리보기 팩에 전달합니다. 해당 팩이 없거나 가상 입력을 지원하지 않으면 텍스트는 읽기 전용 텍스트로, 바이너리는 HEX로 표시합니다. Store와 Deflate를 지원하며 암호화 항목·미지원 압축 방식 및 손상된 항목은 원인을 표시합니다. ZIP64와 분할 ZIP은 지원하지 않습니다.

`xlsx`는 하단 시트 탭과 상단 선택 셀의 주소·표시값을 제공합니다. 행·열 머리글의 경계를 끌어 높이와 너비를 조절하고, 확대 버튼 또는 Ctrl+휠로 시트를 확대·축소할 수 있습니다. 크기 변경은 미리보기에서만 적용됩니다. 첫 행 고정은 워크시트의 1행을 대상으로 하며 기본 켜짐입니다. 필터는 표시값이 일치하는 행을 남기고, 복사는 필터로 숨긴 행을 제외해 탭과 줄바꿈으로 구분합니다. 수식은 저장된 계산 결과를 표시하며 재계산하지 않습니다. 두 팩은 개별적으로 설치할 수 있습니다. 현재 `xlsx` 팩은 실제 파일만 지원하므로 archive 내부의 XLSX는 HEX로 표시됩니다.

- **수동 설치·제거**: 개별 미리보기 팩 ZIP(`NoljaTinyEditor-pack-<id>.zip`)을 `NoljaTinyEditor.exe`가 있는 폴더에 압축 해제(`previews\<id>\`)하면 즉시 활성화되며, 폴더를 삭제하면 깔끔히 제거됩니다.
- **지연 로드 & RSA-2048 서명 검증**: 공식 빌드는 고정된 공개키로 `manifest.sig`(RSA PKCS#1 v1.5 + SHA-256) 및 DLL·리소스 SHA-256 해시를 검증한 뒤 실제 미리보기를 열 때만 로드합니다.
- **본체 + 설치된 미리보기 팩 통합 자동 업데이트**: 24시간에 한 번 자동으로 서명된 `packs-manifest.json`(`packs-manifest.sig`)을 확인하여 본체와 **현재 설치된 서명 미리보기 팩만** 선별 업데이트합니다. (`v1.1.0` 이하 단일 실행 파일 사용자는 릴리스의 `NoljaTinyEditor.exe` 전환판을 통해 분리 구조로 자동 이관됩니다.) 터미널과 통신 도구는 편집기를 종료하고 해당 ZIP을 실행 파일 옆에 풀어 갱신합니다.
- **미리보기 형식 수동 전환**: `보기 → 미리보기 형식` 메뉴 또는 명령 팔레트(`Ctrl+Shift+P`)에서 `자동 감지` 또는 특정 팩/규칙(`XML`, `YAML`, `TOML` 등)으로 전환할 수 있습니다.

---

## Markdown 보완: Mermaid 12.4.1 네이티브 지원

공식 **Mermaid v12.4.1**의 안정화 다이어그램을 기준으로 **25종 다이어그램·차트**를 외부 WebView나 인터넷 연결 없이 네이티브로 렌더링합니다.  
**분할 보기**에서 작성 중인 코드를 실시간으로 확인하고, 각 다이어그램 상단의 **맞춤 / 1:1 / 확대·축소 / 원본 / 이미지(클립보드 복사) / 복사** 버튼으로 바로 활용할 수 있습니다. **파일 → HTML로 내보내기** 시 계산된 스타일이 포함된 독립 SVG로 저장됩니다.

> **전체 25종 다이어그램 상세 가이드 및 전체 캡처 모음**: [Mermaid 네이티브 미리보기 가이드 (docs/mermaid-native-preview.md)](docs/mermaid-native-preview.md)

### 주요 Mermaid 화면 (일부 발췌)

![Flowchart 분할 보기 및 확장 도형](docs/screenshots/mermaid_flowchart_split.jpg)
*Flowchart 분할 보기: 확장 도형(`@{ shape: ... }`), 서브그래프, 곡선, 테마(`redux-color`), 이미지/원문 복사 버튼*

![XY Chart 및 Pie 도넛 차트](docs/screenshots/mermaid_charts_xy_pie.jpg)
*XY Chart(`bar` + `line`, `showDataLabel`) 및 Pie 도넛 차트(`donutHole`, `showData`)*

![Sankey 및 Treemap 다크 모드](docs/screenshots/mermaid_modern_dark.jpg)
*다크 모드 Sankey 그라데이션 흐름도 및 Treemap*

![Class 및 ER 다이어그램](docs/screenshots/mermaid_class_er.jpg)
*Class Diagram(`namespace`, 스테레오타입, 관계) 및 ER Diagram(한글 별칭, `PK`/`FK`/`UK`, 카디널리티)*

### Mermaid 기능 보완 요약
- **지원 다이어그램 25종**: `flowchart`/`graph`, `sequenceDiagram`, `zenuml`, `stateDiagram`/`stateDiagram-v2`, `classDiagram`/`classDiagram-v2`, `erDiagram`, `gantt`, `pie`, `journey`, `timeline`, `quadrantChart`, `xychart`, `packet`, `kanban`, `requirementDiagram`, `mindmap`, `block`, `C4Context`~`C4Deployment`, `gitGraph`, `sankey`, `treemap`, `ishikawa`, `eventmodeling`, `agentflow`, `info`
- **테마 · 배치 · 외관**: 11종 테마 프리셋(`default`, `base`, `dark`, `forest`, `neutral`, `neo`, `neo-dark`, `redux`, `redux-dark`, `redux-color`, `redux-dark-color`), 배치 엔진(`dagre`, `elk`, `grid`), 외관(`classic`, `neo`, `handDrawn`), 물결(`~~~mermaid`) 및 레거시(`flow`, `sequence`) 펜스 지원
- **Flowchart 확장 기능**: 53종 확장 도형, 연결선 ID 및 곡선(`curve: natural` 등), HTML 점선 애니메이션(`animate: true`, `animation: fast/slow`) 및 단계 번호(`step`) 순차 재생, 인라인 Base64 PNG 및 문서 폴더 상대 경로 PNG(`img`), 로컬 아이콘(`localIcons`/`localIconPack`), 안전 `click` 링크(`https://`, `http://`, `mailto:`, `#anchor`), 로컬 CSS 파일 적용·다시 불러오기(`서식 → Mermaid CSS`)
- **화면 품질 및 편의성**: **서식 → Mermaid 다이어그램 안티앨리어싱**(기본 켜짐) 및 **이미지** 버튼으로 다이어그램을 비트맵으로 클립보드에 즉시 복사

---

## Markdown 보완: LaTeX 수식 표현 및 조판 개선

수식 문법 인식부터 OpenType `MATH`(`Cambria Math`) 정밀 조판, 문서 전체 자동 번호, 오프라인 SVG 내보내기, 인쇄/PDF 출력까지 **Wikibooks LaTeX Mathematics 기준 정상 82건(100%) 및 경계·오류 20건 안전 폴백**을 검증했습니다.

### LaTeX 수식 분할 보기 및 다크 모드 캡처

![LaTeX 수식 분할 보기 (라이트 모드)](docs/screenshots/math_split_light.jpg)
*분할 보기: 인라인 `\(…\)` / `$…$` / `$`…`$`, 블록 `\[…\]`, `equation`·`align` 자동 번호 `(1)`·`(2)`·`\tag{A}`, `\cfrac`, `\sqrt[n]{x+1}`, `\left...\middle|\right`, `\begin{cases}`, 이미지 복사*

![LaTeX 수식 고급 조판 (다크 모드)](docs/screenshots/math_preview_dark.jpg)
*다크 모드 미리보기: 그리스 문자 변형, `\mathbb`, `\smallmatrix`, `\binom`, `\iiint`, `array` 구분선, `pmatrix`/`bmatrix`/`vmatrix`, `\widehat`/`\vec`/`\underbrace`, `\color` 그룹 범위*

### LaTeX 수식 보완 내용 요약
- **지원 수식 구분자·환경 확장**: 인라인 `$…$`, GitHub `$`…`$`, `\(…\)`, `\begin{math}…\end{math}` / 블록 `$$…$$`, `\[…\]`, ```` ```math ````, `\begin{displaymath}`, `\begin{equation}`·`equation*`, `\begin{align}`·`align*` (통화 `$100`, 코드 구간, 이스케이프 `\$`는 일반 본문으로 안전 보호)
- **문서 단위 자동 수식 번호**: `equation` 및 `align` 환경에 `(1)`, `(2)` 순서 번호를 자동 부여하며, `\notag` 생략과 `\tag{...}` 사용자 지정 라벨, 좁은 화면에서의 수식-번호 겹침 방지 배치를 지원합니다.
- **정밀 조판 및 기호·환경 확장**:
  - 분수·이항계수(`\frac`, `\tfrac`, `\dfrac`, `\cfrac`, `\binom`, `\tbinom`, `\dbinom`), 차수 포함 근호(`\sqrt[n]{...}`), 연분수/중첩 분수 정렬
  - 가변·수동 구분자(`\left`/`\middle`/`\right`, `\big`/`\Big`/`\bigg`/`\Bigg`, `\langle`/`\rangle`, `\|`, `\lfloor`/`\lceil`)
  - 행렬·배열·조건 분기(`array` 열 정렬 `{lcr}`·구분선 `|`·`\hline`, `matrix`/`pmatrix`/`bmatrix`/`vmatrix`/`smallmatrix`, `cases`, `aligned`, `\substack`)
  - 그리스 문자 변형(`\epsilon`/`\varepsilon`, `\phi`/`\varphi`, `\theta`/`\vartheta`, `\kappa`/`\varkappa`, `\rho`/`\varrho`), 글꼴 변형(`\mathbb`, `\mathcal`, `\mathfrak`, `\mathscr`, `\mathrm`, `\mathbf`, `\mathsf`, `\mathtt`), 한글 포함 `\text{...}`
  - 악센트·화살표·수평 중괄호(`\widehat`, `\vec`, `\overline`, `\underline`, `\ddot`, `\overrightarrow`, `\overbrace`, `\underbrace`), 단항/이항 부호 간격, 수동 간격(`\,`, `\:`, `\;`, `\!`, `\quad`, `\qquad`), 수식 색상(`{\color{...} ...}`) 및 `\mathbin`
- **글꼴 선택 & 이미지 복사 & 오프라인 HTML**: `서식 → 미리보기 글꼴...`에서 수식 글꼴·배율을 지정할 수 있으며, 수식 블록 상단의 **이미지** 버튼으로 수식을 클립보드에 복사하거나 외부 네트워크 요청 0건의 독립 SVG HTML / PDF로 내보낼 수 있습니다.

---

## v1.2.3 주요 버그 수정 및 안정성 개선

v1.1.0 이후 보고·검출된 아래의 주요 버그들이 **모두 수정**되었습니다.

1. **Markdown 편집 중 `Ctrl+방향키` 단어 이동 및 한글 커서 위치 오작동 수정**
   - 한글 문장 편집 중 단어 앞에 `**` 등 마크다운 강조를 입력한 뒤 `Ctrl+오른쪽/왼쪽 화살표`를 누르면 한글 단어 중간으로 커서가 이동하거나 이후 좌우 이동이 어긋나던 문제를 수정했습니다.
   - Gap Buffer 경계를 가로지르는 UTF-8 스타일 너비 측정(`measure_utf8_span_styled`), 비ASCII 문자 앞 `fast_horiz_skip` 정지 경계, CRLF(`\r\n`)에서의 `DocNextWord`/`DocPrevWord` 공백 판정 오류를 함께 수정하고 회귀 테스트(2,070회 비교)로 검증했습니다.
2. **자동 줄바꿈(`WordWrap`) `End` 키 · `Ctrl+Backspace` 제어 문자 입력 버그 수정**
   - 자동 줄바꿈 상태에서 `End` 키 입력 시 잘못된 오프셋이 초기값으로 쓰여 줄 끝 이동이 어긋나던 문제를 수정했습니다.
   - 편집창·찾기 막대·명령 팔레트에서 `Ctrl+Backspace` 입력 시 `0x7F`(DEL) 문자가 문서에 삽입되던 문제를 차단했습니다.
3. **세로 스크롤바 불필요 공간 차지 및 분할 보기 스크롤·재그리기 오류 수정**
   - 세로 스크롤바가 필요하지 않을 때는 폭 공간을 비우지 않고 필요할 때만 공간을 확보하도록 수정했습니다.
   - 분할 보기 양방향 스크롤 동기화, 창 크기 조절 시 레이아웃, 부분 무효화 재그리기 성능을 개선했습니다.
4. **SQLite 미리보기 안정성 및 페이지 복원 오류 수정**
   - 탭 전환 후 페이지 위치가 유지되지 않던 문제, 큰 `TEXT`/`BLOB` 조회 시 페이지 메모리(`page_bytes`) 초과 위험, 잠긴/손상 DB 및 `WITHOUT ROWID` 테이블 예외 처리, ABI v1 경계 호환성 문제를 수정했습니다.
5. **CSV 대용량 경계·선택 오류 및 다중 팩 매칭 모호성 해결**
   - `256 KiB` 초기 인덱싱 경계를 걸치는 인용 따옴표/멀티라인 셀, 헤더 전용/빈 필터 결과에서의 전체 선택·복사 경계 오류를 수정했습니다.
   - `.jsonl`/`.ndjson` 파일이 `{`로 시작할 때 `json` 팩과 동률 충돌해 두 팩이 모두 비활성화되던 문제를 확장자 우선 매칭 규칙으로 해결했습니다.
6. **업데이터 롤백·무결성 검증 및 대용량 XML 응답성 개선**
   - 업데이트 중 파일 잠금·저널 손상 시 이전 EXE/언어/팩 전체를 안전하게 복원하도록 보강하고, 수십 MB 대용량 XML 파일 열기·필터 시 UI가 멈추지 않도록 비동기 백그라운드 처리로 개선했습니다.

---

## 주요 기능 안내

### Markdown 편집 · 탐색 · 출력
- **보기 전환 (`Ctrl+Shift+V`)**: **텍스트 / 분할 / 미리보기** 전환 및 양방향 스크롤 동기화
- **목차와 탐색**: 목차 패널(`Ctrl+Shift+E`), 제목 검색 이동(`Ctrl+Shift+O`), 폴더 탐색기(`Ctrl+Shift+D`), **마우스 뒤로/앞으로 버튼(`XBUTTON1`/`XBUTTON2`) 및 `Alt+좌/우` 내비게이션**
- **편집 · 정렬 · 글꼴**: 굵게(`Ctrl+B`), 기울임(`Ctrl+I`), 코드(`Ctrl+Shift+C`), 링크(`Ctrl+K`), 표/목록 정리(`Ctrl+Shift+B`), **미리보기 역할별 글꼴 설정(`서식 → 미리보기 글꼴...`)**
- **공유와 출력**: HTML 내보내기(Mermaid·LaTeX SVG 오프라인 내장), **Microsoft Print to PDF**, 인쇄(`Ctrl+P`), 웹뷰 열기(`Ctrl+Shift+M`)

### 다중 탭 · 대용량 편집 · 작업 공간
- **멀티 탭 & 창 제어**: 탭 헤더 드래그 순서 변경, **미저장 탭 번호 매김(`제목 없음 1`, `2`…)**, 닫은 탭 다시 열기(`Ctrl+Shift+T`), **모든 탭 닫기(`파일 → 모든 탭 닫기`)**, 다중 프로세스 탭 전달
- **파일 → 모든 파일 저장**은 수정된 쓰기 가능 탭을 순서대로 저장합니다. 새 문서는 저장 위치를 묻고, 취소하거나 저장에 실패하면 해당 탭에서 멈춥니다. 단축키는 `[Shortcuts]`의 `FileSaveAll`에서 지정할 수 있습니다.
- **Hot Exit & 최근 파일**: 미저장 편집·탭·창 위치 자동 복원(대용량 증분 로그 지원), 최근 파일 개수 설정(`NoljaTinyEditor.ini`의 `RecentMax`, 최대 99개)
  - NTE에서 실행 파일 옆의 `NoljaTinyEditor.ini`를 열고 `[Recent]`의 `RecentMax=20`처럼 값을 수정한 뒤 저장할 수 있습니다. 창 위치, 열린 탭과 최근 파일 목록은 현재 세션을 따릅니다. 일부 화면 설정은 재시작 후 반영되며 자동 저장 시 주석과 알 수 없는 키는 유지되지 않습니다.
- **비활성 탭 절전**은 자동으로 동작합니다. 탭을 떠난 뒤 30초부터 재생성 가능한 미리보기를, 1분부터 줄바꿈과 레이아웃 캐시를 정리합니다. 이력이 없는 일반 파일은 3분부터, 수정 내용이나 실행 취소 이력이 있는 문서는 5분부터 본문과 이력을 절전 처리합니다. 최근 미리보기의 본문은 최대 5분까지 유지할 수 있습니다.
  - 탭을 다시 선택하면 수정 내용과 실행 취소·다시 실행 위치를 복원합니다. 원본 파일은 저장 명령을 내릴 때까지 변경하지 않습니다. 실행 취소 이력은 현재 실행 중에만 유지되며 재시작 후에는 기존 Hot Exit 정책을 따릅니다.
  - 필요할 때 `session` 폴더에 암호화되지 않은 `sleep-*.tmp`를 만들고 기록한 내용을 검증합니다. 기록에 실패하면 해당 문서를 메모리에 유지합니다. 복원하거나 탭을 닫으면 Windows가 임시 파일을 삭제합니다. 큰 문서는 절전과 복원 시 디스크 입출력 시간이 걸릴 수 있습니다.
  - 편집 화면과 미리보기의 세로 위치는 탭에서 따로 관리합니다. 분할 화면의 자동 스크롤 동기화나 YAML·TOML·XML·JSONL 미리보기의 세로 휠 이동만으로는 절전이 막히지 않습니다. 탭을 다시 선택하면 파싱 결과를 재생성하고 스크롤 위치를 복원합니다.
  - 절전을 지원하는 config 팩(YAML·TOML·XML)과 JSONL 팩은 필터, 선택, 트리 또는 상세 행의 펼침 상태를 유지한 채 파싱 데이터와 색인을 해제합니다. 탭을 다시 열면 같은 문서 버전에서 선택과 위치를 복원합니다. 이 상태는 실행 중에만 유지되며 프로그램을 종료하면 사라집니다.
  - 실시간 로그, 통신 탭, 가상 문서와 상태 복원을 지원하지 않는 팩에서 조작한 미리보기는 본문 절전에서 제외됩니다.
- **편리한 텍스트 편집**:
  - 선택 블록 없이 `Ctrl+X` / `Ctrl+C`로 **한 줄 잘라내기 / 복사**
  - **선택한 문자열 블록을 마우스 드래그로 원하는 위치로 이동**
  - **세로(컬럼) 선택 (`Alt+드래그` / `Alt+Shift+방향키`)**
  - **사용자 정의 단축키**: `NoljaTinyEditor.ini`의 `[Shortcuts]` 섹션에서 명령별 단축키 지정 가능
- **파일 메모리 매핑**은 32 MiB 이상에서 기존 대용량 경로를 사용합니다. 4 MiB 이상 32 MiB 미만은 자동 감지 시 UTF-8 유효성과 줄바꿈을 검사합니다. CRLF·UTF-16·CP949 등 변환이 필요한 경우에는 기존 편집 버퍼를 사용합니다. 매핑된 문서는 텍스트 편집이 가능하며 Hex 모드는 읽기 전용입니다.
- **명령 팔레트 (`Ctrl+Shift+P`)**: 모든 메뉴, 설정, 인코딩, 미리보기 형식/규칙, Hex 구조체 프리셋 즉시 검색 실행

### 코드 강조 · Hex 편집기 · 검색 · 테마
- **구문 강조 & 코드 정리**: C/C++/C#/Java/Python/JS/TS/Go/Rust/PowerShell/Shell/Batch/SQL/HTML/XML/CSS/JSON/YAML/INI/TOML 강조 및 `Ctrl+Shift+B` Beautify
- **Hex 뷰어/편집기 (`Ctrl+Shift+H`)**: 오프셋/바이트/문자 보기, 읽기 전용 토글(`Ctrl+Shift+R`), 데이터 인스펙터(`Ctrl+Shift+I`), 엔트로피 미니맵, 바이트 블록 선택(`Ctrl+E`), C 구조체 오버레이(`PE`, `ELF`, `PNG`, `ZIP`, 사용자 정의 struct), 엔디안 인식 수치 검색
- **검색 · 인코딩 · 로그 테일**: 정규식/Hex 검색(`Ctrl+F`/`Ctrl+H`), 줄·`0x` 오프셋 이동(`Ctrl+G`), 인코딩(`UTF-8`, `UTF-16`, `EUC-KR/CP949`, `ANSI`) 및 `CRLF`/`LF` 변환, 실시간 로그 테일(`Ctrl+Shift+L`)
- **라이트 / 다크 모드 & 다국어**: 고해상도 DPI 스케일링, 커스텀 타이틀바, 한국어(`lang\ko.ini`)/영어 UI, 한글 IME 인라인 조합

---

## 주요 단축키

| 기능 | 단축키 |
| :--- | :--- |
| 새 탭 / 열기 / 저장 | `Ctrl+N` / `Ctrl+O` / `Ctrl+S` |
| 탭 닫기 / 닫은 탭 다시 열기 | `Ctrl+W` / `Ctrl+Shift+T` |
| 다음 / 이전 탭 | `Ctrl+Tab` / `Ctrl+Shift+Tab` |
| 찾기 / 바꾸기 / 줄·오프셋 이동 | `Ctrl+F` / `Ctrl+H` / `Ctrl+G` |
| 명령 팔레트 | `Ctrl+Shift+P` |
| 보기 모드 전환 (텍스트 / 분할 / 미리보기) | `Ctrl+Shift+V` |
| Markdown 목차 / 제목으로 이동 | `Ctrl+Shift+E` / `Ctrl+Shift+O` |
| 코드·Markdown 정렬 (Beautify) | `Ctrl+Shift+B` |
| Hex 모드 / 읽기 전용 / 인스펙터 | `Ctrl+Shift+H` / `Ctrl+Shift+R` / `Ctrl+Shift+I` |
| 실시간 로그 테일 | `Ctrl+Shift+L` |
| 글꼴 확대 / 축소 / 초기화 | `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |

---

## 명령줄 실행 파라미터 (CLI)

단독 파일 뷰어(Total Commander Lister 대용)나 읽기 전용 열기를 위한 실행 파라미터를 지원합니다.

```bat
NoljaTinyEditor.exe --single --readonly --esc-exit "D:\path\to\file.txt"
NoljaTinyEditor.exe -rse "D:\path\to\file.txt"
```

- **읽기 전용 (`-r`, `/r`, `-ro`, `--readonly`)**: 문서를 읽기 전용으로 엽니다. (`Ctrl+Shift+R` 또는 상태 표시줄 `[읽기전용]` 버튼으로 해제 가능)
- **단독 파일 모드 (`-s`, `/s`, `--single`, `--no-tabs`)**: 탭 막대와 세션 복원을 끄고 파일 하나만 엽니다.
  - `--single --readonly`를 함께 사용하면 모니터 작업 영역 안에서 임의의 위치에 열립니다. 이 창을 이동하거나 닫아도 일반 창의 저장 위치는 유지됩니다.
- **ESC 키로 종료 (`-e`, `/e`, `-esc`, `--esc`, `--esc-exit`)**: `ESC` 키로 바로 종료합니다.
- **툴바 표시 지정 (`--toolbar`, `--no-toolbar`, `--toolbar=on|off`)**: `NoljaTinyEditor.ini` 설정과 무관하게 툴바를 강제로 표시하거나 숨깁니다.
- **조합 (`-rs`, `-re`, `-se`, `-rse` 등)**: 순서 무관하게 조합 가능합니다.

자세한 옵션은 [명령줄 실행 파라미터 문서](docs/cli-parameters.md)를 참고하세요.
