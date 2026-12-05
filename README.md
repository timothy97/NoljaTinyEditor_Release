# NoljaTinyEditor

**단독 `.exe` 한 파일(약 855 KB) · 기본 메모리 ~5.5 MB · 수 GB 파일 무지연 편집**  
외부 런타임(.NET, Electron, CRT 등) 없이 **순수 Win32 API와 C**만으로 제작된 초경량 Windows용 **텍스트 · Markdown · 코드 · Hex · JSON · CSV · 이미지 에디터**입니다.

| 핵심 강점 | 상세 내용 |
| :--- | :--- |
| **단독 EXE 즉시 실행** | 설치 과정이나 외부 DLL(.NET, WebView, Visual C++ 재배포 패키지 등) 없이 **`NoljaTinyEditor.exe` 단일 파일만으로 즉시 실행** (한국어 UI는 선택 사항인 `lang\ko.ini`만 추가) |
| **최소 실행 파일 크기** | `/NODEFAULTLIB`(`TINY_NO_CRT`) + `kernel32`/`user32`/`gdi32` 3개 시스템 라이브러리만 링크하여 **약 855 KB (`876,032 B`)**의 극소형 바이너리 유지 (아이콘 리소스 포함) |
| **극강의 메모리 절약** | 기본 실행·소스 편집 시 전용 메모리(Private) **약 5.5 MB** 수준 / WinHTTP·WIC·Direct2D·IMM32 지연 로드 / 제로-핸들 GDI 렌더링으로 RAM 점유 최소화 |
| **수 GB 파일 즉시 편집** | `32 MB` 이상 대용량 파일을 **4 MB 슬라이딩 MMAP + Piece Table 오버레이**로 RAM 낭비 없이 즉시 열어 편집 가능 (길이 동일 수정은 변경 바이트만 제자리 즉시 저장, 길이 변경 시 `64 KB` 스트리밍 임시 파일로 안전 교체) |

하나의 가벼운 실행 파일로 Markdown 작성 및 실시간 미리보기, 다중 언어 구문 강조, 대용량 JSON 트리 · CSV 테이블 탐색, 이미지·SVG 뷰어, 바이너리 Hex 인스펙터까지 모두 처리하며, 선택형 외부 미리보기 팩(SQLite 등)으로 확장할 수 있습니다.

> **실행 파일 다운로드**: [NoljaTinyEditor_Release (GitHub Releases)](https://github.com/timothy97/NoljaTinyEditor_Release/releases/latest)

---

## 화면 미리보기

### Markdown 편집 · 실시간 미리보기 · 목차
![Markdown 분할 보기와 목차](docs/screenshots/markdown_split_outline.jpg)

### Markdown 미리보기 전용 (다크 모드)
![Markdown 다크 미리보기](docs/screenshots/markdown_preview_dark.jpg)

### 코드 구문 강조와 다중 탭
![C 코드 구문 강조와 다중 탭](docs/screenshots/code_tabs.jpg)

### Hex 편집기 · 데이터 인스펙터 · PE 구조체 오버레이
![Hex 보기와 PE 구조체 인스펙터](docs/screenshots/hex_inspector.jpg)

### JSON 분할 보기 · 트리 탐색
![JSON 분할 보기와 트리 탐색](docs/screenshots/json_tree.jpg)

### CSV 분할 보기 · 테이블 탐색 · 필터링
![CSV 분할 보기와 테이블 미리보기](docs/screenshots/csv_preview.jpg)

### 선택형 SQLite 미리보기 팩 (외부 팩 확장)
![SQLite 데이터베이스 테이블 및 행 미리보기](docs/screenshots/sqlite_preview.jpg)

### 이미지 뷰어 (다크 모드 · 줌 · 체커보드)
![이미지 뷰어 다크 모드](docs/screenshots/image_viewer.jpg)

### SVG 소스 편집 · 실시간 벡터 미리보기
![SVG 분할 보기와 벡터 미리보기](docs/screenshots/svg_viewer.jpg)

캡처에 사용한 [Markdown 예제](docs/markdown-demo.md)를 직접 열어 기능을 살펴볼 수 있습니다.

---

## Markdown 편집과 미리보기

`.md` 문서를 열면 상단 서식 도구 모음에서 **텍스트**, **분할**, **미리보기**를 선택할 수 있습니다. 분할 보기에서는 왼쪽에서 원본을 편집하고 오른쪽에서 결과를 확인하며, 스크롤 위치가 양방향으로 동기화됩니다. `Ctrl+Shift+V`로 보기 모드를 순환합니다.

- **문서 구성**: 제목, 인용문, 목록, 체크리스트, 표, 구분선, 코드 블록과 이미지, 링크 및 문서 내 앵커를 미리 봅니다. 링크 참조와 각주도 사용할 수 있습니다.
- **코드 블록**: 언어별 구문 강조와 복사 버튼을 제공하며, 긴 코드는 줄바꿈 또는 가로 스크롤로 볼 수 있습니다.
- **수식과 다이어그램**: 인라인·블록 수식과 일부 Mermaid 흐름도·시퀀스 다이어그램을 기본 미리보기에서 표시합니다. `웹뷰` 명령으로 브라우저 렌더링을 열 수도 있습니다. 기본 렌더러의 문법 지원 범위는 제한적입니다.
- **목차와 탐색**: 목차 패널에서 제목을 선택해 이동하거나 제목 검색 창에서 원하는 위치를 찾습니다. 폴더 탐색기는 작업 폴더와 Markdown 파일 필터를 제공합니다.
- **편집 명령**: 굵게, 기울임, 링크와 코드 서식을 단축키나 서식 메뉴에서 적용합니다. `정렬`은 Markdown 표와 목록, 코드 블록 등의 형식을 정리합니다.
- **공유와 출력**: 도구 모음 또는 파일 메뉴에서 HTML·PDF로 내보내거나 인쇄합니다. PDF 출력은 Windows의 **Microsoft Print to PDF** 프린터를 사용합니다. HTML에서 KaTeX와 Mermaid를 불러오는 경우 인터넷 연결이 필요합니다.

### Markdown 단축키

| 기능 | 단축키 |
| :--- | :--- |
| 텍스트 / 분할 / 미리보기 전환 | `Ctrl+Shift+V` |
| 굵게 / 기울임 / 링크 / 코드 | `Ctrl+B` / `Ctrl+I` / `Ctrl+K` / `Ctrl+Shift+C` |
| Markdown 정리 | `Ctrl+Shift+B` |
| 목차 패널 / 제목으로 이동 | `Ctrl+Shift+E` / `Ctrl+Shift+O` |
| 폴더 탐색기 / 웹뷰 | `Ctrl+Shift+D` / `Ctrl+Shift+M` |
| 인쇄 | `Ctrl+P` |

---

## 다중 탭과 작업 공간

- **멀티 탭**: Markdown, 소스 코드, 로그와 바이너리 파일을 함께 열고 `Ctrl+Tab` / `Ctrl+Shift+Tab`으로 이동하거나 **탭 헤더를 드래그 앤 드롭**해 순서를 바꿀 수 있습니다. 닫은 탭은 `Ctrl+Shift+T`로 다시 열 수 있습니다. 다른 프로세스에서 연 파일도 실행 중인 창에 새 탭으로 전달됩니다.
- **Hot Exit (증분 세션 자동 복원)**: 저장하지 않은 편집 내용과 열린 탭·창 위치를 종료 시 자동 저장하고 재실행 시 복원 (대용량 편집 시 변경분만 증분 로그에 기록하여 빠른 저장·복구)
- **파일 탐색 & 외부 변경 감지**: 파일 드래그 앤 드롭, 최근 파일 목록, 탭 툴팁과 폴더 트리(폭 드래그 조절, 디렉터리 자동 감시, 사용자 필터 프리셋 관리)를 지원합니다. 열린 파일이 외부에서 수정되면 탭 활성화 시 감지해 새로 고침 여부를 확인합니다.
- **한 줄 잘라내기 / 복사**: 텍스트 편집 중 선택된 블록 없이 `Ctrl+X` / `Ctrl+C`를 누르면 커서가 위치한 한 줄을 잘라내기 / 복사합니다.
- **수 GB 대용량 파일 편집·저장**: 32 MB 미만 문서는 Gap Buffer를, 32 MB 이상 수 GB 파일은 **4 MB 슬라이딩 MMAP + Piece Table 오버레이**를 사용하여 파일 전체를 RAM에 올리지 않고도 즉시 열어 편집(삽입/삭제/바꾸기/Undo·Redo/Hex)할 수 있습니다. 길이 변화가 없는 수정(Overwrite/동일 길이 치환)은 변경된 구간만 제자리에 즉시 덮어쓰고, 길이가 변하는 수정은 64 KB 청크 스트리밍으로 임시 파일에 기록한 뒤 안전하게 교체합니다.
- **세로(컬럼/블록) 선택 (`Alt+드래그` / `Alt+Shift+방향키`)**: 여러 줄 동시 입력 및 편집
- **명령 팔레트 (`Ctrl+Shift+P`)**: 모든 메뉴 명령, 설정, 인코딩, 미리보기 형식, Hex 구조체 프리셋을 검색하여 즉시 실행

## 코드와 설정 파일 편집

확장자에 맞춰 키워드, 문자열, 주석 등을 강조해 소스와 설정 파일의 구조를 읽기 쉽게 표시합니다. 지원 언어에는 **C, C++, C#, Java, Python, JavaScript, TypeScript, Go, Rust, PowerShell, Shell, Batch, SQL**과 **HTML, XML, CSS, JSON, YAML, INI/TOML** 등이 포함됩니다. Markdown의 코드 블록에도 언어별 강조가 적용됩니다.

`Ctrl+Shift+B`로 JSON, XML, HTML, CSS와 중괄호 기반 코드를 정리할 수 있습니다. 찾기·바꾸기, 정규식 검색, 줄 이동, 블록 선택과 다중 탭을 함께 사용해 소스와 로그를 살펴볼 수 있습니다.

## JSON 트리 · CSV 테이블 · 이미지 & SVG 뷰어

- **JSON 트리 보기**: `.json` 파일을 열면 분할 보기에서 원본과 함께 **접기/펼치기 가능한 트리 뷰**, 노드 수 표시, 키워드/`$.경로[*]` 필터링, 미니맵, **JSONPath / 값 복사**를 제공하며 수백 MB 대용량 JSON도 희소 인덱스로 빠르게 탐색합니다.
- **CSV / TSV 테이블 미리보기**: `.csv`, `.tsv` 파일을 열면 `원본 / 분할 / 테이블` 모드로 RFC 4180 파싱된 표를 표시합니다. `,`/`Tab`/`;`/`|` 구분자 자동 감지 및 전환, 고정 헤더 행 토글, 열 정렬(숫자/문자 인식), 열 너비 드래그 조절, 행 필터링(`/`), 셀 선택/복사, HTML 내보내기를 지원하며, **128행 희소 블록 인덱스 + 64-bit SWAR 백그라운드 인덱싱**으로 수백 MB·수백만 행 CSV도 부분 잘림 없이 부드럽게 스크롤합니다.
- **이미지 · SVG 뷰어**: `PNG`, `JPEG`, `BMP`, `GIF`, `WebP` 이미지(멀티프레임 포함)와 `SVG` 벡터 그래픽을 줌(`Fit` / `1:1` / 확대·축소) 및 **투명 체커보드 배경** 토글과 함께 바로 확인할 수 있으며, `.svg`는 소스 편집과 실시간 벡터 미리보기를 동시에 지원합니다.

## 선택형 외부 미리보기 팩 (Preview Packs & SQLite 팩)

기본 실행 파일(`NoljaTinyEditor.exe`)은 외부 의존성 없이 초경량 상태를 유지하며, 필요할 때만 **외부 미리보기 팩(`previews/<pack-id>/`)**을 추가해 새로운 파일 형식 뷰어를 확장할 수 있습니다.

- **지연 로드(Lazy Load) & 격리 탐색**: 첫 형식 판별 시 `previews/` 폴더의 `manifest.txt` 메타데이터(ID, 버전, ABI v1, 아키텍처, 입력 방식 `file`/`buffer`, 확장자, 선택적 16진수 매직 헤더, DLL 파일명, SHA-256)만 읽고, 해당 형식을 실제로 미리보기할 때만 SHA-256 해시·ABI·경로 보안 검증 후 DLL을 로드합니다. (일반 텍스트/코드 작업 시 DLL 로드 0회)
- **미리보기 형식 수동 전환**: `보기 -> 미리보기 형식` 메뉴 또는 명령 팔레트(`Ctrl+Shift+P`)에서 `자동 감지`, `Markdown`, `JSON`, `CSV`, `이미지` 또는 설치된 외부 팩으로 즉시 전환할 수 있습니다.
- **공식 SQLite 미리보기 팩 (`NoljaTinyEditor-pack-sqlite.zip`)**:
  - `NoljaTinyEditor.exe`가 있는 폴더에 압축을 해제해 `previews\sqlite\` (`sqlite_pack.dll`, `manifest.txt`)를 두면 `.db`, `.sqlite`, `.sqlite3`, `.db3` 파일(`SQLite format 3` 헤더)을 **읽기 전용**으로 열어 좌측 테이블 목록과 우측 행·열 데이터 표(최대 100행 미리보기, WAL 최신 커밋 조회, 잠금/손상 DB 안전 처리 및 Hex 전환)를 바로 확인할 수 있습니다.

## Hex 뷰어 · 편집기와 바이너리 분석

- **바이트 보기와 편집**: `Ctrl+Shift+H`로 Hex 보기로 전환하고 오프셋, 바이트와 문자 표현을 함께 확인합니다. 편집 가능한 파일은 읽기 전용 상태를 `Ctrl+Shift+R`로 전환할 수 있습니다.
- **데이터 인스펙터 & 엔트로피 미니맵**: `Ctrl+Shift+I`로 커서 위치의 바이트를 부호 있는 정수·부호 없는 정수, `Float32/64`, `UTF-8/UTF-16` 등으로 해석하고, 엔트로피 미니맵 및 바이트 블록 범위 선택(`Ctrl+E`)을 지원합니다.
- **구조체 오버레이**: `PE / DOS`, `ELF`, `PNG`, `ZIP` 등의 프리셋이나 중첩 struct/array를 지원하는 사용자 정의 C 스타일 구조체를 적용해 필드의 위치와 값을 색상으로 구분합니다.
- **검색과 이동**: Hex 바이트 패턴 및 엔디안 인식 정수/실수(`i8~u64`, `f32/f64`)를 검색하고, 10진수 또는 `0x` 16진수 오프셋으로 이동할 수 있습니다.

## 검색 · 인코딩 · 실시간 로그
- **찾기 / 바꾸기 (`Ctrl+F`, `Ctrl+H`)**: 대소문자 구분, 정규식(Regex), **Hex 바이트 검색** 지원
- **줄 / 바이트 오프셋 이동 (`Ctrl+G`)**: 10진수 및 16진수(`0x...`) 오프셋 점프
- **인코딩 & 개행 문자 전환**: `UTF-8`, `UTF-8 BOM`, `UTF-16 LE/BE`, `EUC-KR (CP949)`, `ANSI` 및 `CRLF`/`LF` 원클릭 변환
- **실시간 로그 테일 (`Ctrl+Shift+L`)**: 파일 변경을 실시간 감시하며 끝부분 자동 추적

## 테마 · 다국어 · 업데이트
- **라이트 / 다크 모드 & 커스텀 타이틀바**: 고해상도 DPI 스케일링, 다크 테마 팝업 메뉴, 한국어(`lang\ko.ini`)/영어 UI 및 한글 IME 조합 중 인라인 표시 지원
- **비강제 자동 업데이트 확인**: 실행 시 GitHub Releases(`NoljaTinyEditor_Release`)를 조용히 확인하며, 새 버전이 있을 때만 타이틀바에 알림 버튼을 표시하고 사용자가 직접 실행할 때 SHA-256·PE 헤더 검증 후 안전하게 교체 및 재시작

---

## 주요 단축키

| 기능 | 단축키 |
| :--- | :--- |
| 새 탭 / 열기 / 저장 | `Ctrl+N` / `Ctrl+O` / `Ctrl+S` |
| 탭 닫기 / 닫은 탭 다시 열기 | `Ctrl+W` / `Ctrl+Shift+T` |
| 다음 / 이전 탭 | `Ctrl+Tab` / `Ctrl+Shift+Tab` |
| 찾기 / 바꾸기 / 이동 | `Ctrl+F` / `Ctrl+H` / `Ctrl+G` |
| 명령 팔레트 | `Ctrl+Shift+P` |
| 보기 모드 전환 (텍스트/분할/미리보기) | `Ctrl+Shift+V` |
| Markdown 목차 / 제목 이동 | `Ctrl+Shift+E` / `Ctrl+Shift+O` |
| 코드 정렬 / 정리 (Beautify) | `Ctrl+Shift+B` |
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
- **단독 파일 모드 (`-s`, `/s`, `--single`, `--no-tabs`)**: 탭 막대와 세션 복원을 끄고 파일 하나만 엽니다. (파일명은 제목 표시줄에 표시)
- **ESC 키로 종료 (`-e`, `/e`, `-esc`, `--esc`, `--esc-exit`)**: `ESC` 키를 눌러 프로그램을 바로 종료합니다. (찾기 막대·모달·IME 조합 중에는 먼저 닫힘)
- **조합 (`-rs`, `-re`, `-se`, `-rse` 등)**: 읽기 전용(`r`), 단독 파일(`s`), ESC 종료(`e`) 옵션을 순서 무관하게 함께 조합합니다.

자세한 옵션 목록과 Total Commander 연동 방법은 [명령줄 실행 파라미터 문서](docs/cli-parameters.md)를 참고하세요.

---

## 설치 및 실행

1. [최신 릴리스](https://github.com/timothy97/NoljaTinyEditor_Release/releases/latest)에서 `NoljaTinyEditor-base.zip`(또는 `NoljaTinyEditor.exe`와 `ko.ini`)을 다운로드합니다.
2. 한국어 UI를 사용하려면 실행 파일과 같은 폴더 아래에 `lang\ko.ini` 경로로 배치합니다. (`NoljaTinyEditor-base.zip` 압축 해제 시 자동 구성됩니다. 언어 파일이 없으면 영어 UI로 실행됩니다.)
3. **SQLite 미리보기 팩 설치(선택 사항)**: `NoljaTinyEditor-pack-sqlite.zip`을 `NoljaTinyEditor.exe`가 있는 폴더에 압축 해제하여 `previews\sqlite\sqlite_pack.dll`과 `previews\sqlite\manifest.txt`가 놓이도록 하면 `.db`, `.sqlite`, `.sqlite3`, `.db3` 파일을 읽기 전용 테이블로 바로 미리볼 수 있습니다. (자세한 사양은 [미리보기 팩 매니페스트 문서](docs/preview-pack-manifest.md) 참고)
4. 별도 설치 없이 `NoljaTinyEditor.exe`를 실행합니다.

[소스 코드 저장소](https://github.com/timothy97/NoljaTinyEditor)에서 코드와 빌드 방법을 확인할 수 있습니다.

## 빌드 방법 (Windows / MSVC)

Visual Studio Build Tools 또는 Visual Studio(C++ x64)가 설치된 환경에서 루트 디렉터리의 `build.bat`을 실행합니다.

```bat
build.bat
```

- CRT 없이(`/NODEFAULTLIB /DTINY_NO_CRT`) `kernel32.lib`, `user32.lib`, `gdi32.lib`만 링크하여 `build\NoljaTinyEditor.exe`와 `build\lang\ko.ini`를 생성합니다.
