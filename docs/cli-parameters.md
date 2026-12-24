# NoljaTinyEditor 명령줄 실행 파라미터

`NoljaTinyEditor.exe`를 명령 프롬프트, 배치 스크립트, 또는 **Total Commander** 같은 파일 관리자의 외부 뷰어(Lister 대용)로 실행할 때 사용할 수 있는 명령줄(CLI) 파라미터 안내입니다.

---

## 기본 구문

```bat
NoljaTinyEditor.exe [옵션...] [파일경로...]
```

- 아무런 파라미터 없이 실행하면 기존과 동일하게 멀티 탭 모드 및 이전 세션(Hot Exit / 열린 탭) 복원으로 시작합니다.
- 옵션과 파일 경로의 순서는 자유롭게 배치할 수 있습니다(예: `-r -s file.txt` 또는 `file.txt /r /s`).
- 모든 옵션은 **대소문자를 구분하지 않습니다**(`-R`, `--ReadOnly`, `/S` 등 모두 동일하게 동작).
- 최대 16개(`MAX_CLI_FILES`)의 파일 경로 인자를 동시에 전달할 수 있습니다. (단독 파일 모드에서는 첫 번째 파일만 열립니다.)

---

## 옵션 목록

### 두 파일 바로 비교

```bat
NoljaTinyEditor.exe --compare "D:\원본 파일.txt" "D:\수정 파일.txt"
NoljaTinyEditor.exe --readonly --compare "D:\원본 파일.txt" "D:\수정 파일.txt"
```

`/compare`와 `--diff`도 같은 동작을 합니다. 기존 파일 두 개를 순서대로 왼쪽과 오른쪽에 배치합니다. 상대 경로는 호출한 작업 폴더에서 해석합니다. 새 프로세스에서 비교하며 이전 세션을 복원하지 않습니다. `--single`과 함께 사용할 수 없습니다. 파일명 자체가 옵션과 같으면 `--compare --` 다음에 경로를 적으세요.

서명된 Diff 팩이 필요합니다. 텍스트는 파일당 최대 64 MiB, 바이너리는 파일당 최대 16 MiB까지 비교합니다. 텍스트 행은 비교 창에서 F2로 편집할 수 있습니다. D로 변경만 표시하고 −와 +로 문맥 줄 수를 조절합니다. [두 파일 비교 화면](screenshots/v1.2.5/diff.png)과 [Total Commander 설정 및 파일 비교 사용법](total-commander-compare.md)을 참고하세요.

### 1. 읽기 전용 모드 (Read-Only)

실행 파라미터로 여는 파일을 읽기 전용 상태로 엽니다.

| 옵션 (동의어) | 설명 |
| :--- | :--- |
| `-r`, `/r` | CLI로 여는 파일을 읽기 전용으로 설정 |
| `-ro`, `/ro` | `-r`과 동일 |
| `--readonly`, `-readonly`, `/readonly` | `-r`과 동일 |
| `--read-only`, `-read-only`, `/read-only` | `-r`과 동일 |

**동작 방식:**
- 텍스트, Markdown, 코드, Hex 등 모든 문서 형식에 읽기 전용 보호가 적용됩니다.
- Hot Exit로 세션을 복원하면 마지막으로 기록한 문서의 읽기 전용 설정도 유지됩니다. 잠긴 문서가 포함된 세션은 v6 형식으로 저장되므로 v5까지만 지원하는 이전 편집기에서 복원할 수 없습니다. 이전 버전으로 돌아가기 전에 미저장 작업을 별도로 저장하세요.
- 입력, 삭제, 붙여넣기, 잘라내기, 실행 취소/다시 실행, 바꾸기, 코드 정렬(Beautify), Markdown 서식/체크박스 토글, 개행 문자 변경, `저장(Ctrl+S)`이 차단됩니다.
- 복사(`Ctrl+C`), 모두 선택(`Ctrl+A`), 찾기(`Ctrl+F`), 줄/오프셋 이동(`Ctrl+G`), 미리보기/Hex 전환, 인쇄/내보내기, 다른 이름으로 저장(`Ctrl+Shift+S`)은 정상 동작합니다.
- **읽기 전용 강제 해제**: 대용량 스트리밍(MMAP) 파일이 아닌 경우, 아래 방법 중 하나로 언제든 읽기 전용을 해제하여 즉시 편집 및 저장할 수 있습니다.
  - 상태 표시줄 우측 하단의 **`[RO]` / `[읽기전용]`** 버튼 클릭
  - Hex 모드 탭 막대 우측의 **`[RO]` / `[읽기전용]`** 버튼 클릭
  - 단축키 **`Ctrl+Shift+R`**
  - 메뉴 **보기 → 읽기 전용** (`View → Read-Only`) 또는 명령 팔레트(`Ctrl+Shift+P`)

---

### 2. 단독 파일 모드 (탭 비활성화)

멀티 탭 UI와 세션 복원을 끄고 단일 파일 뷰어/에디터처럼 동작합니다.

| 옵션 (동의어) | 설명 |
| :--- | :--- |
| `-s`, `/s` | 단독 파일 모드로 실행 (탭 막대 숨김) |
| `-1`, `/1` | `-s`와 동일 |
| `--single`, `-single`, `/single` | `-s`와 동일 |
| `--single-file`, `-single-file`, `/single-file` | `-s`와 동일 |
| `--no-tabs`, `-no-tabs`, `/no-tabs` | `-s`와 동일 |

**동작 방식:**
- 상단 탭 막대를 표시하지 않으며, 파일명은 제목 표시줄에만 표시됩니다.
- 이전 멀티 탭 세션(Hot Exit `session.dat` 및 `open_files`)을 복원하지 않으며, 종료 시에도 기존 멀티 탭 세션을 덮어쓰지 않습니다.
- 시작 시 폴더 탐색기 사이드바를 자동으로 열지 않습니다(필요 시 `Ctrl+Shift+D` 또는 타이틀바 `Files` 버튼으로 열 수 있음).
- 여러 파일 경로를 전달해도 첫 번째 파일만 열립니다.
- 창 내에서 다른 파일을 열거나 드래그 앤 드롭하면 새 탭을 만들지 않고 현재 문서를 교체합니다(수정된 내용이 있으면 저장 여부를 확인).
- 새 탭(`Ctrl+N`), 탭 닫기(`Ctrl+W`), 닫은 탭 다시 열기(`Ctrl+Shift+T`), 탭 전환(`Ctrl+Tab` / `Ctrl+Shift+Tab`)은 비활성화됩니다.

---

### 3. ESC 키로 종료 모드 (`-e`, `--esc`)

`ESC` 키를 눌러 프로그램을 즉시 종료할 수 있도록 활성화합니다. (외부 파일 뷰어/Lister 용도로 실행할 때 유용합니다.)

| 옵션 (동의어) | 설명 |
| :--- | :--- |
| `-e`, `/e` | `ESC` 키로 프로그램 종료 활성화 |
| `-esc`, `/esc`, `--esc` | `-e`와 동일 |
| `--esc-exit`, `-esc-exit`, `/esc-exit` | `-e`와 동일 |
| `--escape-exit`, `-escape-exit`, `/escape-exit` | `-e`와 동일 |
| `--exit-on-esc`, `-exit-on-esc`, `/exit-on-esc` | `-e`와 동일 |

**동작 방식:**
- 찾기/바꾸기 막대나 팝업/대화상자가 열려 있거나 한글 IME 조합 중이 아닐 때 `ESC`를 누르면 창 종료(`WM_CLOSE`)가 실행됩니다. (수정된 내용이 있는 경우 저장 여부를 확인합니다.)
- 찾기 막대나 모달 창이 열린 상태에서는 먼저 해당 UI를 닫은 뒤 다음 `ESC` 입력 시 종료됩니다.

---

### 4. 툴바 표시 지정 (`--toolbar`, `--no-toolbar`)

`NoljaTinyEditor.ini`의 `[Toolbar] ShowToolbar` 설정과 무관하게 해당 실행의 툴바 표시 여부를 강제로 지정합니다.

| 옵션 (동의어) | 설명 |
| :--- | :--- |
| `--toolbar`, `-toolbar`, `/toolbar` | 툴바를 강제로 표시 |
| `--show-toolbar`, `-show-toolbar`, `/show-toolbar`, `-tb`, `/tb` | `--toolbar`와 동일 |
| `--toolbar=on\|1\|true\|show` (`-`, `/`, `:` 허용) | 툴바를 강제로 표시 |
| `--no-toolbar`, `-no-toolbar`, `/no-toolbar` | 툴바를 강제로 숨김 |
| `--hide-toolbar`, `-hide-toolbar`, `/hide-toolbar`, `-notb`, `/notb` | `--no-toolbar`와 동일 |
| `--toolbar=off\|0\|false\|hide` (`-`, `/`, `:` 허용) | 툴바를 강제로 숨김 |

**동작 방식:**
- 명령줄 지정은 현재 실행 창에만 적용되며 `NoljaTinyEditor.ini`에 저장된 기본 `ShowToolbar` 설정을 덮어쓰지 않습니다.

---

### 5. 조합 및 구분자 옵션

| 옵션 | 설명 |
| :--- | :--- |
| `-rs`, `-re`, `-se`, `-rse` 등 (`-`/`/` + `r`,`s`,`e` 조합) | 읽기 전용(`-r`), 단독 파일(`-s`), ESC 종료(`-e`) 플래그를 한 번에 조합 (순서 무관) |
| `--` | 옵션 파싱 종료 구분자. `--` 뒤에 오는 인자는 `-`나 `/`로 시작하더라도 모두 파일 경로로 처리 |

- 큰따옴표(`"..."`)로 감싼 인자는 옵션 플래그로 해석하지 않고 파일 경로로 처리합니다(예: `"-r"`이라는 이름의 파일 열기).

---

## 사용 예시

### 일반 멀티 탭 모드에서 파일 열기

```bat
NoljaTinyEditor.exe "D:\docs\notes.md"
NoljaTinyEditor.exe -r "D:\logs\app.log"
NoljaTinyEditor.exe --readonly "a.txt" "b.txt"
```

### 단독 파일 뷰어(Lister) 모드로 열기

v1.2.5부터 단독 파일 모드(`-s`, `--single`)에서는 창 위치와 크기를 일반 편집 모드와 별도로 저장하고 복원합니다. 읽기 전용이나 Esc 종료 옵션을 함께 쓰는 외부 뷰어 창의 크기를 바꿔도 일반 편집 창의 배치는 유지됩니다.

```bat
NoljaTinyEditor.exe --single --readonly "D:\logs\server.log"
NoljaTinyEditor.exe -rs "D:\src\main.c"
NoljaTinyEditor.exe "D:\README.md" /s /r
```

### Total Commander 외부 뷰어(Lister) 연동 예시

1. Total Commander에서 **구성(Configuration) → 옵션(Options) → 보기/편집(Edit/View)**으로 이동합니다.
2. **외부 뷰어(External viewer)** 항목에 아래와 같이 입력합니다.

```text
"C:\Path\To\NoljaTinyEditor.exe" --single --readonly "%1"
```

또는 축약형:

```text
"C:\Path\To\NoljaTinyEditor.exe" -rs "%1"
```

이제 Total Commander에서 파일을 선택한 뒤 `Alt+F3`(또는 기본 뷰어를 외부 뷰어로 지정한 경우 `F3`)을 누르면 탭 없는 읽기 전용 뷰어로 즉시 열리며, 필요 시 `Ctrl+Shift+R` 또는 하단 `[읽기전용]` 버튼을 눌러 편집 모드로 전환할 수 있습니다.
