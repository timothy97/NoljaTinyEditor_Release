# NoljaTinyEditor

외부 런타임(.NET, Electron, CRT 등) 없이 **Win32 API와 C**로 제작된 Windows용 **텍스트 · Markdown · 코드 · Hex 에디터**입니다.

> **실행 파일 다운로드**: [NoljaTinyEditor_Release (GitHub Releases)](https://github.com/timothy97/NoljaTinyEditor_Release/releases/latest)

---

## 화면 미리보기

### Markdown 실시간 분할 미리보기 (다크 모드)
![Markdown 분할 미리보기](docs/screenshots/md_split_dark.png)

### 코드 구문 강조 & 다중 탭 (라이트 모드)
![코드 구문 강조](docs/screenshots/code_light.png)

### Hex 뷰어 / 편집기 · 데이터 인스펙터 · PE 구조체 오버레이
![Hex 뷰어 및 구조체 인스펙터](docs/screenshots/hex_inspector_dark.png)

---

## 주요 기능

### 1. 초고속 편집 및 다중 탭 워크플로우
- **Gap Buffer + 대용량 메모리 매핑(MMAP)**: 일반 문서는 물론 수백 MB 이상의 대용량 텍스트/바이너리 파일도 빠르게 열람
- **멀티 탭 & 닫은 탭 다시 열기 (`Ctrl+Shift+T`)**: 드래그 앤 드롭, 최근 열어 본 파일(MRU), 탭 툴팁 지원
- **Hot Exit (세션 자동 복원)**: 저장하지 않은 편집 내용과 열린 탭·창 위치를 종료 시 자동 저장하고 재실행 시 복원
- **세로(컬럼/블록) 선택 (`Alt+드래그` / `Alt+Shift+방향키`)**: 여러 줄 동시 입력 및 편집
- **명령 팔레트 (`Ctrl+Shift+P`)**: 모든 메뉴 명령, 설정, 인코딩, Hex 구조체 프리셋을 검색하여 즉시 실행
- **폴더 탐색기**: 폴더 트리에서 파일을 열고 Markdown 파일만 표시하도록 필터링

### 2. 코드 구문 강조 및 자동 정리
- **20개 언어 구문 강조**: C, C/C++ Header, C#, Java, Python, TypeScript, JavaScript, JSON, HTML, XML, CSS, PowerShell, SQL, YAML, Shell, Go, Rust, Batch, INI/TOML, Plain Text
- **코드 정렬 / 정리 (`Ctrl+Shift+B`)**: JSON, XML, HTML, CSS 및 중괄호 기반 코드 포맷팅

### 3. Markdown 실시간 미리보기
- **텍스트 / 분할 / 미리보기 전용 모드 (`Ctrl+Shift+V`)**: 제목, 목록, 체크박스, 표, 코드 블록, 인라인 서식, 클릭 가능한 링크/앵커 지원
- **양방향 스크롤 동기화** 및 별도 **Markdown 미리보기 글꼴** 설정
- **문서 개요와 서식 도구 모음**: 제목 이동, 보기 전환, 문서 정리 및 내보내기
- **수식과 Mermaid**: 기본 미리보기에서 수식과 일부 다이어그램 표시, 브라우저 렌더링 제공
- **내보내기 및 인쇄**: HTML, PDF 및 프린터 출력. HTML의 수식과 Mermaid 렌더링에는 인터넷 연결이 필요할 수 있습니다.

### 4. Hex 뷰어 / 편집기 & 바이너리 분석
- **Hex 뷰어 & 편집 모드 (`Ctrl+Shift+H`)** 및 **읽기 전용 토글 (`Ctrl+Shift+R`)**
- **Hex 데이터 인스펙터 (`Ctrl+Shift+I`)**: 커서 위치의 `Int8~64`, `UInt8~64`, `Float32/64`, `UTF-8/UTF-16` 리틀/빅 엔디안 실시간 해석
- **구조체 오버레이**: `PE / DOS`, `ELF`, `PNG`, `ZIP` 등 내장 프리셋 및 사용자 정의 C 구조체(`uint32_t`, `char[]` 등) 필드 색상 매핑

### 5. 검색 · 인코딩 · 실시간 로그 테일
- **찾기 / 바꾸기 (`Ctrl+F`, `Ctrl+H`)**: 대소문자 구분, 정규식(Regex), **Hex 바이트 검색** 지원
- **줄 / 바이트 오프셋 이동 (`Ctrl+G`)**: 10진수 및 16진수(`0x...`) 오프셋 점프
- **인코딩 & 개행 문자 전환**: `UTF-8`, `UTF-8 BOM`, `UTF-16 LE/BE`, `EUC-KR (CP949)`, `ANSI` 및 `CRLF`/`LF` 원클릭 변환
- **실시간 로그 테일 (`Ctrl+Shift+L`)**: 파일 변경을 실시간 감시하며 끝부분 자동 추적

### 6. 테마 · 다국어 · 안전한 비강제 업데이트
- **라이트 / 다크 모드 & 커스텀 타이틀바**: 고해상도 DPI 스케일링, 한국어(`lang\ko.ini`)/영어 UI 지원
- **비강제 자동 업데이트 확인**: 실행 시 GitHub Releases(`NoljaTinyEditor_Release`)를 조용히 확인하며, 새 버전이 있을 때만 타이틀바에 알림 버튼을 표시하고 사용자가 직접 실행할 때 SHA-256·PE 헤더 검증 후 안전하게 교체 및 재시작

---

## 주요 단축키

| 기능 | 단축키 |
| :--- | :--- |
| 새 탭 / 열기 / 저장 | `Ctrl+N` / `Ctrl+O` / `Ctrl+S` |
| 탭 닫기 / 닫은 탭 다시 열기 | `Ctrl+W` / `Ctrl+Shift+T` |
| 찾기 / 바꾸기 / 이동 | `Ctrl+F` / `Ctrl+H` / `Ctrl+G` |
| 명령 팔레트 | `Ctrl+Shift+P` |
| 보기 모드 전환 (텍스트/분할/미리보기) | `Ctrl+Shift+V` |
| 코드 정렬 / 정리 (Beautify) | `Ctrl+Shift+B` |
| Hex 모드 / 읽기 전용 / 인스펙터 | `Ctrl+Shift+H` / `Ctrl+Shift+R` / `Ctrl+Shift+I` |
| 실시간 로그 테일 | `Ctrl+Shift+L` |
| 글꼴 확대 / 축소 / 초기화 | `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |

---

## 설치 및 실행

1. [최신 릴리스](https://github.com/timothy97/NoljaTinyEditor_Release/releases/latest)에서 `NoljaTinyEditor.exe`와 `ko.ini`를 다운로드합니다.
2. 한국어 UI를 사용하려면 실행 파일과 같은 폴더 아래 `lang/ko.ini`로 파일을 배치합니다. 언어 파일이 없으면 영어 UI로 실행됩니다.

소스 코드는 [NoljaTinyEditor 저장소](https://github.com/timothy97/NoljaTinyEditor)에서 확인할 수 있습니다.

## 빌드 방법 (Windows / MSVC)

Visual Studio Build Tools 또는 Visual Studio(C++ x64)가 설치된 환경에서 루트 디렉터리의 `build.bat`을 실행합니다.

```bat
build.bat
```

- CRT 없이(`/NODEFAULTLIB /DTINY_NO_CRT`) `kernel32.lib`, `user32.lib`, `gdi32.lib`만 링크하여 `build\NoljaTinyEditor.exe`와 `build\lang\ko.ini`를 생성합니다.

