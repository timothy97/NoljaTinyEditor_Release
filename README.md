# NoljaTinyEditor

외부 런타임이나 무거운 설치 프로그램 없이 **단일 실행 파일(약 440 KB)**로 바로 실행되는 초경량 고속 **텍스트 · Markdown · 코드 · Hex 에디터**입니다.

> **최신 버전 다운로드**: [GitHub Releases (v1.0.0)](https://github.com/timothy97/NoljaTinyEditor_Release/releases/latest)
> **소스 코드 저장소**: [timothy97/NoljaTinyEditor](https://github.com/timothy97/NoljaTinyEditor)

---

## 화면 미리보기

### Markdown 실시간 분할 미리보기 (다크 모드)
![Markdown 분할 미리보기](docs/screenshots/md_split_dark.png)

### 코드 구문 강조 & 다중 탭 (라이트 모드)
![코드 구문 강조](docs/screenshots/code_light.png)

### Hex 뷰어 / 편집기 · 데이터 인스펙터 · PE 구조체 오버레이
![Hex 뷰어 및 구조체 인스펙터](docs/screenshots/hex_inspector_dark.png)

---

## 주요 제공 기능

### 1. 빠른 대용량 편집 & 편리한 탭 작업
- **대용량 파일 지원 (Gap Buffer + MMAP)**: 수백 MB 이상의 로그·데이터 파일도 빠르게 열람
- **멀티 탭 & 닫은 탭 다시 열기 (`Ctrl+Shift+T`)**: 파일 드래그 앤 드롭, 최근 파일 목록(MRU) 지원
- **세션 자동 복원 (Hot Exit)**: 저장하지 않은 문서와 열린 탭·창 위치를 자동 저장해 다음 실행 시 그대로 복원
- **세로(컬럼/블록) 선택 (`Alt+드래그` / `Alt+Shift+방향키`)**: 여러 줄 동시 편집 지원
- **명령 팔레트 (`Ctrl+Shift+P`)**: 모든 기능·설정·인코딩·Hex 프리셋을 키워드로 즉시 실행

### 2. 코드 구문 강조 & 자동 포맷 정리
- **20개 언어 구문 강조**: C, C/C++ Header, C#, Java, Python, TypeScript, JavaScript, JSON, HTML, XML, CSS, PowerShell, SQL, YAML, Shell, Go, Rust, Batch, INI/TOML, Plain Text
- **코드 정렬 / 정리 (`Ctrl+Shift+B`)**: JSON, XML, HTML, CSS 및 중괄호 기반 코드 자동 정리

### 3. Markdown 실시간 미리보기
- **텍스트 / 분할 / 미리보기 전용 모드 (`Ctrl+Shift+V`)**: 제목, 표, 체크박스, 코드 블록, 인라인 서식, 클릭 가능한 링크/앵커 지원
- **양방향 스크롤 동기화** 및 별도 **Markdown 미리보기 글꼴** 설정

### 4. Hex 뷰어 / 바이너리 편집기 & 구조체 분석
- **Hex 뷰어 & 편집 모드 (`Ctrl+Shift+H`)** 및 **읽기 전용 전환 (`Ctrl+Shift+R`)**
- **실시간 데이터 인스펙터 (`Ctrl+Shift+I`)**: 커서 위치 바이트의 `Int8~64`, `UInt8~64`, `Float32/64`, `UTF-8/UTF-16` 리틀/빅 엔디안 값 즉시 확인
- **구조체 오버레이**: `PE / DOS`, `ELF`, `PNG`, `ZIP` 내장 프리셋 및 사용자 정의 C 구조체(`uint32_t`, `char[]` 등) 필드 색상 매핑

### 5. 검색 · 인코딩 · 실시간 로그 감시
- **찾기 / 바꾸기 (`Ctrl+F`, `Ctrl+H`)**: 대소문자 구분, 정규식(Regex), **Hex 바이트 패턴 검색** 지원
- **줄 / 바이트 오프셋 이동 (`Ctrl+G`)**: 10진수 및 16진수(`0x...`) 위치로 바로 이동
- **인코딩 & 개행 변환**: `UTF-8`, `UTF-8 BOM`, `UTF-16 LE/BE`, `EUC-KR (CP949)`, `ANSI` 및 `CRLF`/`LF` 원클릭 전환
- **실시간 로그 테일 (`Ctrl+Shift+L`)**: 로그 파일이 갱신될 때 자동으로 끝부분 추적

### 6. 테마 · 다국어 · 안전한 비강제 업데이트
- **라이트 / 다크 모드 & 한국어/영어 UI**: 고해상도 DPI 스케일링 지원
- **비강제 업데이트 알림**: 새 버전이 릴리즈되면 타이틀바 우측에 알림 버튼(`↑ 업데이트`)이 표시되며, 사용자가 원할 때 클릭해 릴리즈 노트를 확인하고 SHA-256·PE 검증 후 안전하게 업데이트할 수 있습니다.

---

## 설치 및 실행 방법
1. [Releases](https://github.com/timothy97/NoljaTinyEditor_Release/releases/latest)에서 `NoljaTinyEditor.exe`를 다운로드합니다.
2. 한국어 메뉴/UI를 사용하려면 함께 배포된 `ko.ini`를 실행 파일과 같은 폴더 아래 `lang\ko.ini` 위치에 둡니다. (없으면 기본 영어로 실행됩니다.)
3. 별도 설치 과정 없이 `NoljaTinyEditor.exe`를 바로 실행합니다.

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