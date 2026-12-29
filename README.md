# NoljaTinyEditor

**v1.2.6 · Windows x64**　[**설치형 다운로드**](https://github.com/timothy97/NoljaTinyEditor_Release/releases/download/v1.2.6/NoljaTinyEditor-Setup.exe)　·　[**포터블 ZIP 다운로드**](https://github.com/timothy97/NoljaTinyEditor_Release/releases/download/v1.2.6/NoljaTinyEditor-standard.zip)　·　[Full ZIP · Nolja Link 포함](https://github.com/timothy97/NoljaTinyEditor_Release/releases/download/v1.2.6/NoljaTinyEditor-full.zip)　·　[전체 배포 파일](https://github.com/timothy97/NoljaTinyEditor_Release/releases/tag/v1.2.6)

**초경량 코어 `.exe`(1,149.5 KiB) · 대용량 파일 편집 · 서명형 모듈러 미리보기 팩**

본체는 별도의 .NET이나 Electron 설치 없이 **Win32 API와 C**로 동작하는 초경량 Windows용 **텍스트 · 코드 · Hex 에디터**입니다.

Markdown(Mermaid 25종 · LaTeX 수식) · JSONL/NDJSON · XML/YAML/TOML · CSV/TSV · JSON · 이미지/SVG · HTML · PDF · SQLite · ZIP/JAR/APK · Excel XLSX · Parquet/Arrow · 3D 모델/G-code 미리보기 뷰어는 외부 팩(`previews/<id>/`)으로 분리되어 필요할 때만 검증·지연 로드됩니다. 공식 배포 팩은 RSA-2048 서명을 사용합니다.

| 핵심 강점 | 상세 내용 |
| :--- | :--- |
| **경량 코어 + 모듈러 배포** | 본체만 포함한 `base`, 기본 4팩을 포함한 `standard`, 전체 팩을 포함한 `full`, 필요한 기능만 골라 받는 **개별 팩(`pack-<id>`)**으로 구성 |
| **실행 파일 크기** | v1.2.6 x64 본체 1,149.5 KiB |
| **메모리 관리** | 미리보기 팩을 필요할 때 불러오고 비활성 탭의 메모리를 단계적으로 정리합니다. |
| **대용량 파일 편집** | 4 MiB 슬라이딩 메모리 매핑과 Piece Table로 원본을 읽고 변경 내용을 별도로 관리합니다. 변환이 필요 없는 UTF-8 텍스트는 4 MiB부터 매핑할 수 있습니다. |
| **오프라인 완결형 렌더링** | Mermaid 25종 다이어그램과 LaTeX 수식을 브라우저·네트워크 없이 네이티브로 렌더링하고 오프라인 독립 SVG HTML로 내보내기 |

설치형과 포터블 Standard에는 CSV, 이미지, JSON, Markdown이 포함됩니다. 설치형은 현재 사용자 계정에 설치되며 시작 메뉴에서 열 수 있습니다. 포터블은 쓰기 가능한 폴더에 압축을 모두 풀고 실행하세요. 설정과 세션은 따로 보관하므로 전환하기 전에 문서를 저장하세요.

**실행 전 확인**　Windows 공인 게시자 서명이 없어 SmartScreen 경고가 나타날 수 있습니다. 해시가 다르거나 Windows에서 실행을 차단하면 중단하세요. [파일 검증 절차](docs/releases/v1.2.6.md)

<details>
<summary>설치형과 포터블 Standard의 SHA-256 확인</summary>

| 파일 | SHA-256 |
|---|---|
| 설치형 | `d4a90b3c7c53d0102a4f347404d16d9546558424aeadd42593d35b75fb21f329` |
| 포터블 Standard | `17eb35a759daef76d8fe9ca7ac69c1d44e8674f5bb1eb1da305414a6fb39b391` |

PowerShell에서 다운로드한 파일의 위치를 열고 `Get-FileHash -LiteralPath .\NoljaTinyEditor-Setup.exe -Algorithm SHA256`을 실행한 뒤 값을 대조할 수 있습니다.

</details>

---

## v1.2.6 주요 변경 사항

| 3D 모델과 원문을 함께 보기 | 태블릿에서 PC의 문서 편집하기 |
|---|---|
| [![유성 기어의 3D 모델과 OBJ 원문](docs/screenshots/v1.2.6/model3d.png)](docs/screenshots/v1.2.6/README.md) | [![Nolja Link로 여행 노트 편집](docs/screenshots/v1.2.6/link/tablet-tab-edit.png)](docs/link-guide.md) |

Windows 설치형과 함께 3D 모델 미리보기와 Nolja Link가 추가됐습니다. 편집기에서 모델을 돌려 보고, 휴대폰이나 태블릿에서 PC 문서를 읽고 수정해 보세요. v1.2.5 이후 **새 기능과 개선 42건, 버그 수정 23건**을 담았습니다.

**이전 버전 사용자**는 작업 중인 문서를 저장하고 **도움말** 메뉴에서 업데이트를 확인해 본체를 먼저 갱신하세요. v1.2.5에서 업데이트하면 기존 팩 구성을 유지합니다. 이전 Full 사용자도 **도구 → 미리보기 및 확장 팩 관리**에서 새 팩인 **3D 모델**과 **Nolja Link**를 따로 추가하세요. 기존 팩은 **모두 업데이트**로 갱신할 수 있습니다.

- **3D 모델** · 드래그로 회전하고 휠로 확대·축소합니다. `F`로 전체를 화면에 맞추고 **검사**에서 크기와 열린 엣지를 확인하세요.
- **Nolja Link** · 탭을 우클릭해 **휴대폰과 공유…**를 선택하세요. 원문 읽기, Markdown 미리보기, 함께 편집 권한을 따로 관리합니다. [연결과 사용 안내](docs/link-guide.md)
- **문서와 도구** · PDF 목차와 링크를 지원하고 HTML의 CSS 표현을 개선했습니다. 터미널에서는 `Ctrl+Shift+F`로 이력을 검색하고, 통신에서는 수신 행을 더블클릭해 HEX 덤프를 볼 수 있습니다.

[릴리스 안내와 파일 검증](docs/releases/v1.2.6.md) · [3D 모델과 G-code](docs/screenshots/v1.2.6/README.md) · [Link 화면별 사용법](docs/link-guide.md) · [전체 변경 이력](docs/history.md)

---

<details>
<summary>이전 버전의 주요 변경과 화면 · v1.2.5</summary>

## v1.2.5 주요 변경 사항

v1.2.4 이후 미리보기 팩은 9종에서 13종으로, 도구 팩은 2종에서 3종으로 늘었습니다. [전체판 다운로드](https://github.com/timothy97/NoljaTinyEditor_Release/releases/download/v1.2.5/NoljaTinyEditor-full.zip)로 한 번에 설치하거나 기존 편집기를 v1.2.5로 업데이트한 뒤 필요한 팩만 추가하세요.

- **문서와 데이터** · HTML은 연결된 CSS와 로컬 이미지를 함께 표시합니다. PDF는 페이지 이동과 본문 검색을 지원합니다. Parquet·Arrow IPC에서는 필요한 열을 골라 정렬·필터링하고 전체 파일을 검색하거나 CSV로 저장할 수 있습니다.
- **팩 관리** · **도구 → 미리보기 및 확장 팩 관리**에서 설치 상태와 버전을 확인하고 여러 팩을 한 번에 설치·제거하거나 모두 업데이트할 수 있습니다.
- **저장과 복구** · 저장 직전에 외부 변경을 확인합니다. 충돌하면 기본 선택은 취소이며, 다른 이름으로 저장하거나 덮어쓸 수 있습니다. Diff 팩이 있으면 디스크 파일과 먼저 비교할 수 있습니다. 인코딩·BOM·줄바꿈만 바꿔도 미저장 상태로 표시하며, 표현할 수 없는 문자는 위치를 알려 주고 UTF-8 사본 저장을 제안합니다.
- **편집과 탐색** · 현재 탭을 닫으면 직전에 보던 탭으로 돌아갑니다. 방문 이력은 재시작할 때 초기화되며 이력이 없으면 옆 탭이 열립니다. 이름이 같은 탭은 경로로 구분하고, 폴더 항목이 2,000개를 넘어도 이어서 볼 수 있습니다.
- **이미지** · JPEG·TIFF의 EXIF 방향을 반영하며 RAW, PSD 합성 이미지, DDS·TGA·SVGZ를 지원합니다. GIF·APNG·애니메이션 WebP는 재생 버튼이나 `Space`로 재생·일시 정지하고 이전·다음 버튼으로 프레임을 살펴봅니다.
- **개발 도구** · [Git 패널](docs/git-view.md)에서 로컬 브랜치·태그, 이력, 파일별 차이와 미커밋 변경을 읽기 전용으로 확인합니다. [터미널](docs/terminal-pack.md)을 열어 두면 편집기에서 선택한 명령을 우클릭해 실행할 수 있습니다.

[릴리스 안내](docs/releases/v1.2.5.md) · [v1.2.5 화면 모음](docs/screenshots/v1.2.5/README.md) · [전체 변경 이력과 버그 수정](docs/history.md)

---

## v1.2.5 화면으로 보는 새 기능

| HTML 분할 보기 | PDF 문서 탐색 |
|---|---|
| [![HTML과 연결된 CSS 및 로컬 이미지](docs/screenshots/v1.2.5/html.png)](docs/screenshots/v1.2.5/html.png) | [![PDF 페이지 이동과 검색](docs/screenshots/v1.2.5/pdf.png)](docs/screenshots/v1.2.5/pdf.png) |
| 왼쪽에서 소스를 편집하고 오른쪽에서 스타일과 이미지를 확인합니다. | 페이지 번호로 이동하고 문서 안의 문구를 찾습니다. |
| **Parquet·Arrow 데이터 표** | **Diff 문서 비교** |
| [![Parquet 열 선택과 데이터 표](docs/screenshots/v1.2.5/parquet.png)](docs/screenshots/v1.2.5/parquet.png) | [![두 JSON 설정 파일 비교](docs/screenshots/v1.2.5/diff.png)](docs/screenshots/v1.2.5/diff.png) |
| 스키마에서 필요한 열만 선택하고 검색 결과를 확인합니다. | 두 문서의 변경 줄을 나란히 보며 이전·다음 변경으로 이동합니다. |
| **Git 이력** | **터미널로 선택 영역 보내기** |
| [![Git 브랜치와 커밋별 변경 내역](docs/screenshots/v1.2.5/git.png)](docs/screenshots/v1.2.5/git.png) | [![선택한 명령과 CMD 실행 결과](docs/screenshots/v1.2.5/terminal.png)](docs/screenshots/v1.2.5/terminal.png) |
| 브랜치와 커밋을 선택해 변경한 파일과 줄을 확인합니다. | 편집기에서 명령을 선택한 뒤 우클릭해 열린 터미널에서 실행합니다. |

[팩 관리, 저장 충돌, SQLite, 이미지 등 전체 화면과 사용법 보기](docs/screenshots/v1.2.5/README.md)

</details>

## Nolja Link로 문서와 파일 공유

PC에서 **도구 → Nolja Link**를 열거나 문서 탭을 우클릭해 **휴대폰과 공유…**를 누르세요. 같은 네트워크에서 기기별로 승인합니다. 공용 Wi-Fi에서는 신뢰 LAN을 사용하지 마세요. [연결 방식과 여섯 자리 승인](docs/link-guide.md#part-1) · [파일 전송](docs/link-guide.md#part-4) · [수정 제안과 공동 편집](docs/link-guide.md#part-7) · [복구와 연결 종료](docs/link-guide.md#part-11)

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

## 설치형과 포터블, 개별 팩

기본 실행 파일(`NoljaTinyEditor.exe`)은 텍스트·코드·Hex 편집에만 집중하며, 모든 리치 미리보기는 **서명된 외부 팩(`previews/<pack-id>/`)**으로 동작합니다. 필요에 따라 아래 배포본을 선택해 사용할 수 있습니다.

### Windows x64 다운로드 선택하기

설치형은 관리자 권한 없이 오프라인으로 설치할 수 있습니다. 포터블은 아래 ZIP 세 가지 중 하나를 골라 쓰기 가능한 폴더에 압축을 모두 풀어 주세요. 개별 팩에는 본체가 없습니다.

| 배포 파일 | 포함 구성 | 권장 대상 |
|---|---|---|
| **`NoljaTinyEditor-Setup.exe`** | Standard와 같은 본체와 미리보기 4종 | 시작 메뉴와 Windows 앱 제거를 사용할 때 |
| **`NoljaTinyEditor-base.zip`** | 경량 코어(`NoljaTinyEditor.exe`, `lang/ko.ini`)만 포함 | 순수 텍스트·대용량 로그·소스 코드·Hex 편집 전용 |
| **`NoljaTinyEditor-standard.zip`** | 코어 + 기본 미리보기 팩 4종 (`markdown`, `csv`, `json`, `image`) | 일반적인 문서·데이터·이미지 작업 사용자 |
| **`NoljaTinyEditor-full.zip`** | 코어 + 미리보기 14종(`standard`의 4종과 `sqlite`, `jsonl`, `config`, `archive`, `xlsx`, `html`, `pdf`, `columnar`, `diff`, `model3d`) + [터미널](docs/terminal-pack.md), [통신](docs/comm-pack.md), [Git](docs/git-view.md), [Nolja Link](docs/link-guide.md) 도구 | 미리보기와 네 도구를 한 번에 설치할 때 |
| **`NoljaTinyEditor-pack-<id>.zip`** | 개별 미리보기 팩 1종 (`previews/<id>/` 폴더) | 원하는 미리보기만 추가·제거할 때 |
| **`NoljaTinyEditor-pack-terminal.zip`**, **`NoljaTinyEditor-pack-comm.zip`**, **`NoljaTinyEditor-pack-git.zip`**, **`NoljaTinyEditor-pack-link.zip`** | 각각 `tools/terminal/`, `tools/comm/`, `tools/git/`, `tools/link/` 아래에 서명된 도구 한 종류 | `base` 또는 `standard`에 필요한 도구만 추가할 때 |

### 지원 미리보기 팩 목록

| 팩 ID | 번들 | 지원 형식 | 주요 기능 |
|---|---|---|---|
| `markdown` | `standard` | `.md`, `.markdown`, `.mdown`, `.mkd` | CommonMark 0.31.2 + GFM, **Mermaid 25종**, **LaTeX 수식**, HTML/PDF 내보내기 |
| `csv` | `standard` | `.csv`, `.tsv` | 수백 MB 희소 인덱스, 구분자 전환, 정렬/필터, 다중 행 선택(`Shift`/`Ctrl`), 행/셀 복사, 편집 커서 동기화 |
| `json` | `standard` | `.json`, `.jsonc`, `.json5` | 접이식 트리, `$.경로[*]` 필터, 미니맵, 경로·값·하위 트리 복사, 대용량 희소 인덱스 |
| `image` | `standard` | PNG, JPEG, HEIF, RAW, PSD, GIF, APNG, WebP, DDS, TGA, SVG, SVGZ 등 | 확대·축소, 투명 배경, 페이지·밉맵 이동, 애니메이션 재생, SVG 실시간 분할 미리보기 · [이미지 미리보기 예시](docs/screenshots/v1.2.5/README.md#애니메이션-재생과-프레임-이동) |
| `diff` | `full` / 개별 | `.diff`, `.patch`, 현재 텍스트 탭 | 패치 파일 분할 미리보기, **파일** 메뉴에서 다른 탭과 비교(`Ctrl+F7`), 디스크 저장본과 비교(`Ctrl+F8`), 클립보드와 비교(`Ctrl+F9`), 다시 비교(`Ctrl+Shift+F7`) |
| `sqlite` | `full` / 개별 | `.db`, `.sqlite`, `.sqlite3`, `.db3` | 읽기 전용 테이블/행 조회, WAL 지원, 행 필터·이어 검색, 셀/행 복사, 무한 스크롤, SQLite 3.55.0, SELECT 자동완성·쿼리 취소, 관계도 `1:1` 배율 복원과 DDL 줄바꿈·들여쓰기 |
| `jsonl` | `full` / 개별 | `.jsonl`, `.ndjson` | 시간·레벨·메시지 열, 레벨/시간대/`key:value` 필터, 중첩 JSON 및 스택 트레이스 펼침, 원본 줄 이동 |
| `config` | `full` / 개별 | `.xml`, `.xaml`, `.csproj`, `.config`, `.xsd`, `.xsl`, `.xslt`, `.yaml`, `.yml`, `.toml` | XML 속성/네임스페이스, YAML 앵커(`&`)/별칭(`*`)/병합(`<<`), TOML 경로 탐색, 경로/값 복사, 대용량 XML 비동기 파싱 |
| `archive` | `full` / 개별 | `.zip`, `.jar`, `.apk` | 압축을 풀지 않고 경로 검색, 전체 경로 복사, 선택 항목 열기와 목록 복귀 |
| `xlsx` | `full` / 개별 | `.xlsx` | 읽기 전용 시트 전환, 첫 행 고정, 검색·필터 및 사각 영역 TSV 복사 |
| `html` | `full` / 개별 | `.html`, `.htm`, `.xhtml` | 소스와 미리보기 분할 보기, 연결된 CSS와 로컬 이미지 표시, 창 크기를 바꿔도 텍스트 선택 유지 |
| `pdf` | `full` / 개별 | `.pdf` | 페이지 이동, 확대·축소, 문서 내 검색과 여러 페이지의 텍스트 복사 |
| `columnar` | `full` / 개별 | `.parquet`, `.pq`, `.parq`, `.arrow`, `.feather` | 읽기 전용 페이지 탐색, 열 통계, 셀 상세, CSV 저장 |
| `model3d` | `full` / 개별 | `.stl`, `.obj`, `.ply`, `.off`, `.3mf`, `.amf`, `.gltf`, `.glb`, `.gcode`, `.gco`, `.scad` | 3D 모델 회전·확대·축소, 파트별 표시, 단면·법선 검사, G-code 레이어별 경로 보기, OpenSCAD 파라미터 요약 · [실제 화면과 사용법](docs/screenshots/v1.2.6/README.md) |

### 팩 설치와 업데이트

1. **도구 → 미리보기 및 확장 팩 관리**를 엽니다. 현재 파일을 표시할 팩이 없다면 미리보기 안내에서 해당 팩을 찾을 수도 있습니다.
2. 이름으로 검색하거나 종류별로 필터링합니다. 설치 상태와 버전을 확인한 뒤 필요한 팩을 선택해 설치하거나 제거합니다. 설치한 팩을 한꺼번에 갱신하려면 **모두 업데이트**를 선택합니다.
3. 목록 다운로드에 실패하면 네트워크 연결을 확인합니다. 서명 검증에 실패한 파일은 설치하지 마세요. 팩 폴더에 따로 저장한 파일이 있으면 제거가 중단되므로 개인 파일은 폴더 밖에 보관하세요.

[![서명 확인이 끝난 v1.2.6 Full의 전체 팩 18개와 설치 버전](docs/screenshots/v1.2.6/manager.png)](docs/screenshots/v1.2.6/README.md#packs)

**도구 팩**을 선택하면 터미널, 통신, Git, Nolja Link의 설치 상태와 버전을 볼 수 있습니다. [도구 팩 네 가지와 Link 1.0.1 확인](docs/screenshots/v1.2.6/README.md#packs) · [Link 화면 38장으로 배우기](docs/link-guide.md)

### Parquet와 Arrow 사용법

- 저장된 단일 Parquet 파일(무압축·Snappy·ZSTD·GZIP)과 Arrow IPC File·Feather V2(무압축·LZ4 프레임·ZSTD)를 엽니다. Feather V1과 IPC Stream은 형식별 안내를 표시합니다. 미지원 압축에는 ‘지원하지 않는 압축 형식입니다.’가 표시됩니다. 암호화와 외부 파일 참조는 지원하지 않으며 ‘지원하지 않는 파일입니다.’로 표시될 수 있습니다. ZIP 안의 파일은 읽기 전용 HEX로 열리므로 표로 보려면 먼저 압축을 푸세요.
- **스키마**에서 열 이름을 검색하고 체크하면 데이터 표에 즉시 반영됩니다. 처음에는 표시 가능한 첫 8열과 최대 200행을 보여 줍니다. 원본 순서로 최대 32열을 표시하며 모두 해제할 수도 있습니다. List·Struct·Map은 표에서 수량을, 열 정보에서 자식 경로를 표시합니다. Union 등 미지원 열에는 사유를 표시합니다. 전체 행 수를 집계하는 동안에는 계산 중으로, 확인할 수 없으면 알 수 없음으로 표시합니다.
- **데이터 표**에서 행 번호는 행 전체를, 열 머리글 이름은 열 전체를 선택합니다. 드래그, Shift+클릭, Shift+방향키로 범위를 만들고 Ctrl+클릭으로 선택을 더하거나 뺍니다. 휠로 이동해도 선택은 유지됩니다. 머리글 경계를 끌어 너비를 바꾸고 더블클릭으로 현재 페이지 내용에 맞춥니다. **보기 옵션**에서 모든 열 맞춤, 기본 열 너비, 첫 열 고정을 선택할 수 있습니다.
- 표 아래의 처음·이전·다음·마지막 버튼으로 200행씩 이동합니다. **Ctrl+G**로 원본 행 번호를 입력합니다. 전체 행 수를 집계 중이면 확인된 행만 이동할 수 있습니다.
- 열 머리글 오른쪽의 **열 작업**에서 정렬과 조건을 설정합니다. 순서 전환은 오름차순, 내림차순, 원본 순서로 이어집니다. Shift를 누른 채 실행하면 기존 정렬에 추가하고 번호로 우선순위를 표시합니다. **미리보기 행 필터**는 표시 열 중 어느 값이든 문자열을 포함하는 행을 남기며, 개별 열 조건과 함께 적용됩니다. 정렬·필터·Ctrl+F는 현재 페이지에 적용됩니다. 스키마의 열 이름 검색은 행을 걸러내지 않습니다. 두 검색란 모두 마지막 입력 후 250ms가 지나면 반영됩니다. Enter나 ↓를 누르거나 내용을 모두 지우면 바로 반영됩니다. Ctrl+F로 찾은 뒤 F3와 Shift+F3로 다음·이전 일치 항목으로 이동합니다.
- 표에 포커스를 두고 Ctrl+= 또는 Ctrl+Num+로 코드 글꼴을 확대하고 Ctrl+- 또는 Ctrl+Num-로 축소합니다. Ctrl+0은 이 팩의 코드 글꼴 크기를 11pt로 초기화합니다.
- **보기 옵션 → 행 검색**에서 표시 결과, 현재 페이지, 전체 파일과 검색할 열을 선택합니다. 전체 파일 검색은 원본 순서를 사용하며 페이지 조건의 영향을 받지 않습니다. 검색을 중지할 수 있으며 저장한 결과 수와 전체 일치 수를 따로 표시합니다. 숨긴 열의 결과는 셀 상세에서 열립니다.
- 상단의 **선택 열 CSV 복사**는 셀 선택과 관계없이 체크한 열의 헤더와 필터를 통과한 모든 행을 복사합니다. 표에서 Ctrl+A 후 Ctrl+C를 누르거나 Esc로 셀 선택을 해제한 뒤 Ctrl+C를 눌러도 같습니다.
- Ctrl+C와 **보기 옵션 → TSV 복사**는 부분 선택 시 헤더 없이 선택 셀을 복사합니다. 전체 보기에서는 헤더를 포함합니다. 복사 행은 화면 순서, 열은 원본 순서이며 비연속 선택의 빈 교차 위치는 빈 필드로 남습니다. CSV는 쉼표, TSV는 탭으로 필드를 구분합니다. 구분 문자·큰따옴표·개행이 들어간 값은 큰따옴표로 감싸고 내부 큰따옴표는 두 번 씁니다. TSV를 해석하는 프로그램에 따라 인용된 탭과 개행의 붙여넣기 결과가 달라질 수 있습니다.
- 셀을 더블클릭하거나 F2로 **셀 상세 정보**를 엽니다. **원본 값 복사**는 인용 부호 없이 값을 전달하고 NULL은 빈 텍스트로 기록합니다. **보기 옵션**에서 파일 정보와 열 정보도 확인할 수 있습니다. 셀당 1 MiB, UTF-8 표 복사 8 MiB 한도를 적용합니다. CSV·TSV에서 NULL은 빈 필드, 빈 문자열은 `""`이며 수식 후보는 경고와 함께 전달합니다.
- 중첩 셀은 **셀 JSON → JSON 복사**에서 값을 가져옵니다. Map은 입력 순서와 중복 키를 유지하는 키·값 쌍 배열입니다. Binary 셀은 오프셋·Hex·문자를 함께 표시합니다. **바이트 범위**에서 0부터 시작하는 오프셋을 십진수나 `0x`로 입력하고 끝 오프셋 바로 앞까지 복사합니다.
- **열 작업 → 열 통계**에서 파일 메타데이터, 표시 행, 전체 파일 집계 중 하나를 고릅니다. 표시 행과 전체 파일은 **집계**를 누르면 계산을 시작합니다. 자료형이나 메타데이터에 따라 확인할 수 없는 항목은 확인 불가로 표시합니다.
- **보기 옵션 → CSV 저장**에서 현재 표시 결과, 전체 파일의 선택 열, 전체 파일의 지원 열을 고르고 헤더 포함 여부와 저장 경로를 지정합니다. 현재 결과는 표 순서로, 전체 파일은 원본 순서로 저장합니다. 파일 저장은 클립보드용 8 MiB 제한과 별개이며 진행 상황을 표시합니다.

### 압축 파일과 Excel 사용법

`archive`는 선택한 항목을 설치된 미리보기 팩에 전달합니다. 해당 팩이 없거나 가상 입력을 지원하지 않으면 텍스트는 읽기 전용 텍스트로, 바이너리는 HEX로 표시합니다. Store와 Deflate를 지원하며 암호화 항목·미지원 압축 방식 및 손상된 항목은 원인을 표시합니다. ZIP64와 분할 ZIP은 지원하지 않습니다.

`xlsx`는 하단 시트 탭과 상단 선택 셀의 주소·표시값을 제공합니다. 행·열 머리글의 경계를 끌어 높이와 너비를 조절하고, 확대 버튼 또는 Ctrl+휠로 시트를 확대·축소할 수 있습니다. 크기 변경은 미리보기에서만 적용됩니다. 첫 행 고정은 워크시트의 1행을 대상으로 하며 기본 켜짐입니다. 복사할 때 시트에서 숨긴 행과 필터에서 제외된 행을 건너뛰고 탭과 줄바꿈으로 값을 구분합니다. 수식은 저장된 계산 결과를 표시하며 재계산하지 않습니다. `archive`와 `xlsx`를 함께 설치하면 압축 파일 안의 XLSX도 읽기 전용으로 열 수 있습니다.

### 수동 설치와 미리보기 전환

- **수동 설치·제거**는 편집기를 종료한 상태에서 진행합니다. 공식 배포 파일 `NoljaTinyEditor-pack-<id>.zip`을 `NoljaTinyEditor.exe`가 있는 폴더에 내부 경로를 유지해 풉니다. 미리보기 팩은 `previews\<id>\`, 터미널·통신·Git 도구는 `tools\<id>\`에 들어갑니다. 수동으로 제거할 때는 해당 팩 폴더를 설치 경로 밖으로 옮깁니다. 편집기를 다시 실행한 후 대상 파일이나 도구를 열어 확인합니다.
- **지연 로드 & RSA-2048 서명 검증**: 공식 빌드는 고정된 공개키로 `manifest.sig`(RSA PKCS#1 v1.5 + SHA-256) 및 DLL·리소스 SHA-256 해시를 검증한 뒤 실제 미리보기를 열 때만 로드합니다.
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

## v1.2.6에서 해결한 문제

포터블이 연결 프로그램에 이미 등록되어 있어도 기존 등록을 유지한 채 설치됩니다. 저장 중 잠깐 잠긴 파일은 버전을 확인한 뒤 다시 시도합니다. 가로 스크롤바, PDF 입력, HTML 검색, 터미널 복사와 일부 USB 시리얼 장치의 연결 오류도 수정했습니다.

[버그 수정 23건 전체 보기](docs/history.md#버그-패치)

## v1.2.5 주요 버그 수정

- 미리보기나 도구 패널의 한글 입력·찾기·복사가 원문 편집기로 전달되던 문제와 확대·스크롤 후 클릭 위치가 어긋나던 문제를 수정했습니다.
- 복원된 탭의 읽기 전용 설정을 유지하고, 아직 열어 보지 않은 탭도 Diff 비교 대상으로 선택할 수 있게 했습니다.
- 긴 줄을 인쇄할 때 뒷부분이 잘리거나 HTML 내보내기 및 PDF 텍스트 복사에서 일부 내용이 누락되어도 성공으로 표시되던 문제를 수정했습니다.
- 미리보기 팩을 업데이트할 때 사용자 파일이 삭제될 수 있던 문제를 수정했습니다.

[이미지 디코딩, CSV, 터미널 등 버그 수정 19건 전체 보기](docs/releases/v1.2.5.md#버그-수정)

<details>
<summary>이전 버전 기록 · v1.2.3 주요 수정 사항</summary>


v1.1.0 이후 보고·검출된 아래의 주요 문제를 수정했습니다.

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

</details>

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
- **테마와 다국어** (`Light` / `Dark` / Windows 설정을 따르는 `System`): 고해상도 DPI 스케일링, 커스텀 타이틀바, 한국어(`lang\ko.ini`)/영어 UI, 한글 IME 인라인 조합

---

## 주요 단축키

| 기능 | 단축키 |
| :--- | :--- |
| 새 탭 / 열기 / 저장 | `Ctrl+N` / `Ctrl+O` / `Ctrl+S` |
| 선택 영역이 없을 때 현재 줄 삭제 | `Shift+Delete` |
| 탭 닫기 / 닫은 탭 다시 열기 | `Ctrl+W` / `Ctrl+Shift+T` |
| 다음 / 이전 탭 | `Ctrl+Tab` / `Ctrl+Shift+Tab` |
| 찾기 / 바꾸기 / 줄·오프셋 이동 | `Ctrl+F` / `Ctrl+H` / `Ctrl+G` |
| 다른 탭 / 저장본 / 클립보드와 비교 | `Ctrl+F7` / `Ctrl+F8` / `Ctrl+F9` |
| 다시 비교 | `Ctrl+Shift+F7` |
| 명령 팔레트 | `Ctrl+Shift+P` |
| 보기 모드 전환 (텍스트 / 분할 / 미리보기) | `Ctrl+Shift+V` |
| Markdown 목차 / 제목으로 이동 | `Ctrl+Shift+E` / `Ctrl+Shift+O` |
| 코드·Markdown 정렬 (Beautify) | `Ctrl+Shift+B` |
| Hex 모드 / 읽기 전용 / 인스펙터 | `Ctrl+Shift+H` / `Ctrl+Shift+R` / `Ctrl+Shift+I` |
| 실시간 로그 테일 | `Ctrl+Shift+L` |
| 글꼴 확대 / 축소 / 초기화 | `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |

---

## 명령줄 실행 파라미터 (CLI)

두 파일을 바로 비교하려면 Full 또는 서명된 Diff 팩을 설치한 편집기에서 `NoljaTinyEditor.exe --compare "왼쪽.txt" "오른쪽.txt"`를 실행하세요. [Total Commander 설정과 기능 비교](docs/total-commander-compare.md)에서 전용 버튼 추가와 기본 비교 도구 교체 방법을 확인할 수 있습니다.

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
