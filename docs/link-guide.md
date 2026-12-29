# Nolja Link 사용법

Windows PC에서 쓰던 여행 노트를 태블릿으로 함께 고치고, 휴대폰의 파일을 PC로 옮겨 보세요. 휴대폰에는 앱을 설치하거나 계정을 만들 필요 없이 브라우저만 있으면 됩니다.

[편집기 v1.2.6](releases/v1.2.6.md) · [Full ZIP](https://github.com/timothy97/NoljaTinyEditor_Release/releases/download/v1.2.6/NoljaTinyEditor-full.zip) · [Link 도구 팩](https://github.com/timothy97/NoljaTinyEditor_Release/releases/download/v1.2.6/NoljaTinyEditor-pack-link.zip)

1. [어디서 시작할까요?](#part-0)
2. [연결 방식 고르기](#part-1)
3. [QR 확인과 기기별 승인](#part-2)
4. [일반 탭 한 편 함께 고치기](#part-3)
5. [Pocket으로 파일과 메모 보내기](#part-4)
6. [PDF 한 쪽과 파일 미리보기](#part-5)
7. [Preview로 원문과 서식 읽기](#part-6)
8. [Together로 제안과 공동 편집](#part-7)
9. [Remote로 문서 넘기기](#part-8)
10. [Monitor로 로그 확인하기](#part-9)
11. [전송과 보관 한도](#part-10)
12. [초안 복구와 연결 문제](#part-11)
13. [공유 끝내기](#part-12)

<a id="part-0"></a>

## 1. 어디서 시작할까요?

PC에서 **도구 → 미리보기 및 확장 팩 관리**를 열고 **Nolja Link**를 설치하세요. v1.2.6 Full에는 이미 들어 있습니다. 기존 버전에서 업데이트했다면 새 팩을 직접 선택하세요. [팩 관리자에서 설치 버전 확인](screenshots/v1.2.6/README.md#packs) · [Link 개별 다운로드 →](https://github.com/timothy97/NoljaTinyEditor_Release/releases/download/v1.2.6/NoljaTinyEditor-pack-link.zip)

PC와 휴대폰을 같은 네트워크에 연결하세요. PC는 같은 공유기에 유선으로 연결해도 됩니다. 화면을 누르면 크게 볼 수 있습니다.

**열어 둔 글 한 편**을 읽거나 바로 고치려면 PC에서 [문서 탭을 우클릭](#part-3)해 시작하세요. 파일을 주고받거나 댓글과 제안을 검토하려면 **도구 → Nolja Link**를 엽니다.

[![PC의 신뢰 LAN, WebRTC QR, HTTPS 인증서 선택 버튼](screenshots/v1.2.6/link/pc-lan-basic.png)](screenshots/v1.2.6/link/pc-lan-basic.png)

일반 탭 공유와 Link 패널은 한 번에 하나만 사용합니다. 이 안내는 **v1.2.6 · Nolja Link 1.0.1** 기준입니다. 탭의 권한 선택 창은 정식 Full에서 촬영했습니다. 기기 연결과 전송은 v1.2.6 소스로 만든 로컬 시험 환경에서 진행했습니다. 휴대폰과 태블릿은 Edge에서 화면 크기를 맞춰 재현했습니다. **127.0.0.1**은 촬영용 주소입니다. 실제로는 상대 기기와 연결된 네트워크를 고르세요.

<a id="part-1"></a>

## 2. 연결 방식 고르기

### 집이나 개인 핫스팟에서

**신뢰 LAN · 오프라인 → 신뢰 LAN으로 계속**을 누릅니다. 네트워크와 접속자를 모두 신뢰할 수 있을 때만 **동의하고 바로 시작**을 누르세요. PC가 직접 첫 화면을 보내므로 인터넷이나 Edge가 없어도 됩니다.

> **공용 Wi-Fi에서는 신뢰 LAN을 사용하지 마세요.** 첫 화면과 실행 코드가 HTTP로 전달돼 도중에 바뀔 수 있습니다. 여섯 자리 번호를 대조해도 첫 화면의 출처까지 확인할 수는 없습니다.

[![신뢰 LAN으로 연결하기 전 네트워크와 주의 사항 확인](screenshots/v1.2.6/link/pc-lan-confirm.png)](screenshots/v1.2.6/link/pc-lan-confirm.png)

### HTTPS 사이트에서 첫 화면을 열 때

**WebRTC QR · HTTPS → WebRTC QR 시작**을 선택합니다. PC에서 Microsoft Edge가 실행되고 휴대폰에서 인터넷에 접속할 수 있어야 합니다. 휴대폰에 열린 사이트가 PC의 모바일 페이지 주소와 일치할 때만 로컬 네트워크 접근을 허용하세요.

### 인터넷이 차단된 관리망에서

**HTTPS 인증서 · 관리망 → HTTPS 인증서 설정**을 선택합니다. 모바일 브라우저가 신뢰하는 PC 서버 인증서가 필요합니다. 경고가 뜨면 접속을 중단하고 관리자와 인증서 및 접속 주소를 확인하세요.

| WebRTC QR · HTTPS를 선택한 뒤 왼쪽 아래에 나타나는 시작 버튼 | 관리망에서 HTTPS 인증서를 설정하는 위치 |
|---|---|
| [![WebRTC QR · HTTPS를 선택한 뒤 왼쪽 아래에 나타나는 시작 버튼](screenshots/v1.2.6/link/pc-rtc-select.png)](screenshots/v1.2.6/link/pc-rtc-select.png) | [![관리망에서 HTTPS 인증서를 설정하는 위치](screenshots/v1.2.6/link/pc-cert-select.png)](screenshots/v1.2.6/link/pc-cert-select.png) |

세 방식 모두 자료는 PC와 기기 사이에서 직접 오갑니다. 다른 방식으로 자동 전환되지 않으므로 바꾸려면 현재 공유를 종료하고 다시 시작하세요.

<a id="part-2"></a>

## 3. QR 확인과 기기별 승인

1. 휴대폰 카메라로 PC에 표시된 QR을 읽어 브라우저에서 엽니다. 신뢰 LAN에서는 주소와 포트가 PC 표시와 같은지 확인하세요.
2. 휴대폰이 승인 요청을 보내면 PC 이름과 **양쪽의 여섯 자리**를 대조합니다. 번호는 입력할 필요가 없습니다. 낯선 요청이거나 번호가 다르면 PC에서 **거절**하고 휴대폰에서 탭을 닫으세요.
3. 번호가 같으면 PC에서 필요한 작업만 켜고 **승인**합니다. 아래 예시의 확인 번호는 만료됐습니다.

| PC에서 확인 번호와 승인할 전송 방향 확인 | 휴대폰의 승인 대기 화면과 연결 취소 버튼 |
|---|---|
| [![PC에서 확인 번호와 승인할 전송 방향 확인](screenshots/v1.2.6/link/pc-lan-code.png)](screenshots/v1.2.6/link/pc-lan-code.png) | [![휴대폰의 승인 대기 화면과 연결 취소 버튼](screenshots/v1.2.6/link/mobile-lan-waiting.png)](screenshots/v1.2.6/link/mobile-lan-waiting.png) |

QR은 발급한 뒤 **90초 동안 한 번**만 사용할 수 있습니다. QR 사진이나 주소는 전달하지 마세요. 다른 기기는 **기기 추가**로 한 대씩 초대합니다. 승인 대기는 한 번에 한 건, 연결은 최대 네 대까지 가능합니다.

방향은 휴대폰에서 보는 기준입니다. 사진을 PC로 옮길 때는 **PC로 보내기**만, PC의 메모를 휴대폰으로 가져올 때는 **PC에서 받기**만 켜세요. 승인 뒤에도 PC의 **기기 → 기기별 권한**에서 바꿀 수 있습니다. 위 예시에서는 양방향 전송을 위해 두 가지를 모두 켰습니다.

| PC에서 연결된 기기에 허용한 두 전송 방향 | 휴대폰에 나타난 PC로 보내기와 PC에서 받기 |
|---|---|
| [![PC에서 연결된 기기에 허용한 두 전송 방향](screenshots/v1.2.6/link/pc-lan-approved.png)](screenshots/v1.2.6/link/pc-lan-approved.png) | [![휴대폰에 나타난 PC로 보내기와 PC에서 받기](screenshots/v1.2.6/link/mobile-lan-home.png)](screenshots/v1.2.6/link/mobile-lan-home.png) |

파일 전송을 허용해도 다른 탭은 보이지 않습니다. 문서, 탐색, 로그 본문, 편집 권한은 기기별로 따로 선택합니다.

<a id="part-3"></a>

## 4. 일반 탭 한 편 함께 고치기

PC에서 새 문서나 1 MiB 이하의 로컬 일반 텍스트 탭을 우클릭해 **휴대폰과 공유…**를 고릅니다. 문서 이름과 권한을 먼저 확인하세요. 저장하기 전의 변경 내용도 공유됩니다.

[![Markdown 탭의 공유 창에서 고르는 다섯 가지 읽기·편집 권한](screenshots/v1.2.6/link/pc-tab-invite.png)](screenshots/v1.2.6/link/pc-tab-invite.png)

읽기만 허용하려면 **원문 읽기**, 상대도 입력해야 한다면 **함께 편집**을 고르세요. 호환 Markdown 팩을 설치한 PC에서 Markdown 문서를 열면 **미리보기만**, **원문과 미리보기**, **함께 편집 + 미리보기**도 선택할 수 있습니다.

1. [연결 방식을 선택](#part-1)하고 [QR과 번호를 확인](#part-2)합니다. 초대 중에는 PC에서 탭을 바꾸지 마세요. 승인하면 탭에 **공유 중**이 표시됩니다.
2. 태블릿에서 본문을 눌러 입력합니다. 쓰기 가능한 LF 줄바꿈 문서에서 변경이 바로 반영됩니다. 전체 삭제·교체와 **저장은 PC에서** 하세요.

| 공유 중인 부산 여행 노트와 PC 오른쪽 아래 기기 수 | 태블릿에서 부산 여행 노트 원문 편집 |
|---|---|
| [![공유 중인 부산 여행 노트와 PC 오른쪽 아래 기기 수](screenshots/v1.2.6/link/pc-tab-editor.png)](screenshots/v1.2.6/link/pc-tab-editor.png) | [![태블릿에서 부산 여행 노트 원문 편집](screenshots/v1.2.6/link/tablet-tab-edit.png)](screenshots/v1.2.6/link/tablet-tab-edit.png) |

PC 오른쪽 아래의 기기 수를 누르면 편집을 잠시 멈추거나 기기별 권한을 회수할 수 있습니다. 직접 반영하기 전에 검토하고 싶다면 탭 공유를 끝내고 [Together의 수정 제안](#part-7)을 이용하세요.

<a id="part-4"></a>

## 5. Pocket으로 파일과 메모 보내기

### 휴대폰의 파일을 PC에 저장하기

1. 휴대폰에서 **PC로 보내기**를 열고 사진이나 파일 한 개를 고릅니다. **보낼 내용 확인**을 눌러 받을 PC와 파일명, 크기를 확인하고 **보내기**를 누릅니다.
2. 전송 중에는 브라우저 탭을 열어 두세요. **PC 수신함에 도착**이 보이면 PC에서 **PC 수신함**을 엽니다.
3. 보낸 기기와 파일을 확인하고 **다른 이름으로 저장**을 눌러 보관할 위치를 정합니다.

| 태블릿에서 보내기 전 파일 이름과 크기 확인 | PC 수신함에서 부산 여행.md를 다른 이름으로 저장 |
|---|---|
| [![태블릿에서 보내기 전 파일 이름과 크기 확인](screenshots/v1.2.6/link/tablet-lan-review.png)](screenshots/v1.2.6/link/tablet-lan-review.png) | [![PC 수신함에서 부산 여행.md를 다른 이름으로 저장](screenshots/v1.2.6/link/pc-save.png)](screenshots/v1.2.6/link/pc-save.png) |

### PC의 메모나 파일을 태블릿에 남기기

1. PC에서 받을 기기 옆의 **보내기**를 누릅니다. 메모를 적고 **텍스트 확인**을 누르거나 **파일 선택**으로 파일을 고릅니다.
2. 대상을 확인하고 **보내기**를 누릅니다. 태블릿에서 5분 안에 **PC에서 받기**를 열어 **텍스트 받기** 또는 **파일 받기**를 누릅니다.
3. 파일은 먼저 브라우저 수신함에 들어옵니다. 기기에 계속 보관하려면 연결을 끊기 전에 **다운로드**를 누르세요.

| PC에서 보낼 약속 장소 메모와 받을 기기 확인 | 태블릿 수신함에 도착한 파일과 다운로드 버튼 |
|---|---|
| [![PC에서 보낼 약속 장소 메모와 받을 기기 확인](screenshots/v1.2.6/link/pc-send-review.png)](screenshots/v1.2.6/link/pc-send-review.png) | [![태블릿 수신함에 도착한 파일과 다운로드 버튼](screenshots/v1.2.6/link/tablet-lan-receive.png)](screenshots/v1.2.6/link/tablet-lan-receive.png) |

<a id="part-5"></a>

## 6. PDF 한 쪽과 파일 미리보기

### 여행 안내서 첫 쪽만 보여 주기

1. PC에서 원하는 쪽을 연 뒤 PDF 탭을 우클릭해 **이 페이지만 공유**를 선택합니다. 사진이라면 **이 이미지만 공유**를 선택하세요. 두 전송 권한은 꺼 두어도 됩니다.
2. PC에서 보낼 그림과 쪽 번호를 확인하고 상대 기기의 **보기 초대**를 누릅니다. 태블릿에서 90초 안에 **보기**를 누르세요.
3. 태블릿에서 확대하거나 **집중 보기**로 도구를 숨겨 읽습니다. PC에서 쪽을 넘겨도 초대한 쪽이 남습니다. 태블릿의 **닫기**나 PC의 **미리보기 종료**로 끝냅니다.

| PC에서 보기 초대 전에 확인하는 여행 안내서 첫 쪽 | 태블릿에서 파일명과 쪽 번호를 확인한 뒤 보기 또는 거절 선택 |
|---|---|
| [![PC에서 보기 초대 전에 확인하는 여행 안내서 첫 쪽](screenshots/v1.2.6/link/pc-file-proof.png)](screenshots/v1.2.6/link/pc-file-proof.png) | [![태블릿에서 파일명과 쪽 번호를 확인한 뒤 보기 또는 거절 선택](screenshots/v1.2.6/link/tablet-file-invite.png)](screenshots/v1.2.6/link/tablet-file-invite.png) |

| 한 쪽만 공유된 PDF와 아래쪽의 확대·축소 버튼 | 태블릿에서 집중 보기로 확대한 여행 안내서 |
|---|---|
| [![한 쪽만 공유된 PDF와 아래쪽의 확대·축소 버튼](screenshots/v1.2.6/link/tablet-file-page-one.png)](screenshots/v1.2.6/link/tablet-file-page-one.png) | [![태블릿에서 집중 보기로 확대한 여행 안내서](screenshots/v1.2.6/link/tablet-file-focus.png)](screenshots/v1.2.6/link/tablet-file-focus.png) |

> 한 쪽 초대로는 다른 쪽을 열거나 원본을 내려받을 수 없습니다. 파일 자체를 이미 제공했다면 원본을 받을 수 있으므로 일부만 보여 줄 때는 먼저 Pocket으로 보내지 마세요.

### PC에서 보낸 파일 미리보기

PC가 제공한 파일은 **PC에서 받기 → PC로 미리보기**를 누르세요. PC에서 **이 파일만 허용**을 누르면 파일을 내려받기 전에도 볼 수 있습니다.

| PC가 보낸 PDF에서 파일 받기와 PC로 미리보기 중 선택 | PC가 제공한 PDF 한 개의 미리보기 요청 승인 |
|---|---|
| [![PC가 보낸 PDF에서 파일 받기와 PC로 미리보기 중 선택](screenshots/v1.2.6/link/tablet-file-offer.png)](screenshots/v1.2.6/link/tablet-file-offer.png) | [![PC가 제공한 PDF 한 개의 미리보기 요청 승인](screenshots/v1.2.6/link/pc-file-offer.png)](screenshots/v1.2.6/link/pc-file-offer.png) |

### 휴대폰에서 고른 파일 읽기

휴대폰에 있는 파일은 **PC로 보내고 보기**에서 고릅니다. **PC 사용자가 원본 전체를 볼 수 있습니다.** 임시 전송에 동의하고 **미리보기 요청**을 누르면 파일명과 크기가 먼저 전달됩니다. PC에서 90초 안에 승인해야 원본이 전송되며 일반 수신함에는 남지 않습니다.

| 태블릿에서 파일 한 개의 임시 전송에 동의하는 화면 | 휴대폰에서 고른 Markdown 파일의 임시 전송을 PC에서 승인 |
|---|---|
| [![태블릿에서 파일 한 개의 임시 전송에 동의하는 화면](screenshots/v1.2.6/link/tablet-file-consent.png)](screenshots/v1.2.6/link/tablet-file-consent.png) | [![휴대폰에서 고른 Markdown 파일의 임시 전송을 PC에서 승인](screenshots/v1.2.6/link/pc-file-receive.png)](screenshots/v1.2.6/link/pc-file-receive.png) |

### 파일을 보낼 수 있는데 미리보기가 안 될 때

일반 전송 한도는 파일당 512 MiB입니다. **미리보기**는 PC에 해당 팩이 설치되어 있어야 하고 파일별 한도가 더 작습니다. PDF는 32 MiB와 2,048쪽 이하, 이미지는 32 MiB 이하, UTF-8 Markdown(.md)은 원본과 변환 결과가 각각 1 MiB 이하여야 합니다.

v1.2.6의 PC로 미리보기에서는 PNG·JPEG·WebP 등 이미지 확장자 29종을 지원합니다. 애니메이션은 한 장으로 보입니다. AVIF·HEIC·HEIF 원본은 이 방식으로 열 수 없습니다. PC의 이미지 탭에서 열 수 있다면 **이 이미지만 공유**로 보이는 화면을 초대하세요.

마지막 쪽이나 본문을 받은 뒤 15분이 지나면 보기가 끝납니다. 확대와 스크롤로는 시간이 늘어나지 않으며 연결이나 파일 제공이 끝나면 그 전에 닫힙니다.

<a id="part-6"></a>

## 7. Preview로 원문과 서식 읽기

1. PC에서 함께 읽을 탭을 열고 **기기별 권한 → 문서 관리**에서 제목을 대조한 뒤 **현재 문서 공유**를 누르세요. PC에서 다른 탭을 열어도 공유 대상은 그대로입니다.
2. 태블릿에서 **원문**을 열어 줄 번호로 이동하거나 **PC 위치 따라가기**를 켭니다. 직접 스크롤하면 따라가기가 풀립니다.
3. 서식을 보려면 PC에 호환되는 서명된 Markdown 팩이 있어야 합니다. PC에서 문서 옆의 **Markdown**을 켜고 태블릿에서 **Markdown**을 선택합니다.

[![문서 관리에서 공유된 문서 이름과 기기별 선택 항목 확인](screenshots/v1.2.6/link/pc-preview.png)](screenshots/v1.2.6/link/pc-preview.png)

| 태블릿에서 줄 번호와 함께 읽는 원문 | 제목과 목록에 서식이 적용된 Markdown 화면 |
|---|---|
| [![태블릿에서 줄 번호와 함께 읽는 원문](screenshots/v1.2.6/link/tablet-preview.png)](screenshots/v1.2.6/link/tablet-preview.png) | [![제목과 목록에 서식이 적용된 Markdown 화면](screenshots/v1.2.6/link/tablet-markdown.png)](screenshots/v1.2.6/link/tablet-markdown.png) |

원문과 서식 보기는 별도 권한입니다. 그림·수식·Mermaid는 소스나 대체 문구로 보이며 외부 링크와 첨부 파일은 열리지 않습니다.

<a id="part-7"></a>

## 8. Together로 제안과 공동 편집

### 약속 장소를 바꾸기 전에 검토받기

1. PC에서 [원문을 공유](#part-6)하고 **함께 읽기 → 댓글**을 켜면 태블릿에서 구절을 골라 댓글을 달 수 있습니다. 댓글은 원문을 바꾸지 않습니다.
2. PC에서 **수정 제안**을 켭니다. 태블릿에서 약속 장소를 선택하고 **선택한 구절 바꾸기**를 누른 뒤 출구 번호를 덧붙여 **제안 보내기**를 누르세요.
3. PC에서 도착한 **제안 #번호**를 열어 원문과 수정안을 나란히 비교합니다. **승인**하면 원문이 바뀝니다. 거절하거나 검토를 보류할 수도 있습니다. 원문이 이미 바뀌었다면 태블릿에서 최신 구절을 다시 선택해 제안하세요.

| 태블릿에서 약속 장소를 고쳐 쓴 수정 제안 | PC에서 원문과 제안을 나란히 비교하고 승인 또는 거절 |
|---|---|
| [![태블릿에서 약속 장소를 고쳐 쓴 수정 제안](screenshots/v1.2.6/link/tablet-proposal.png)](screenshots/v1.2.6/link/tablet-proposal.png) | [![PC에서 원문과 제안을 나란히 비교하고 승인 또는 거절](screenshots/v1.2.6/link/pc-compare.png)](screenshots/v1.2.6/link/pc-compare.png) |

### 바로 입력하도록 허용하기

한 기기에만 쓰기를 맡기려면 **작성 넘기기**를 선택하세요. PC에서 다시 입력하면 권한을 회수합니다.

같이 쓰려면 **공동 편집**을 선택하세요. PC와 최대 두 기기가 LF 줄바꿈을 쓰는 1 MiB 이하 일반 텍스트 한 탭을 편집합니다. PC에서 승인한 순서로 반영되며 저장도 PC에서 합니다.

| PC에서 문서의 공동 편집 권한 관리 | 태블릿의 함께 쓰기 화면과 참여자 표시 |
|---|---|
| [![PC에서 문서의 공동 편집 권한 관리](screenshots/v1.2.6/link/pc-live.png)](screenshots/v1.2.6/link/pc-live.png) | [![태블릿의 함께 쓰기 화면과 참여자 표시](screenshots/v1.2.6/link/tablet-live.png)](screenshots/v1.2.6/link/tablet-live.png) |

<a id="part-8"></a>

## 9. Remote로 문서 넘기기

1. PC에서 **문서 관리**를 열어 대상 문서의 **탐색**을 켜고 편집 중인 본문을 한 번 클릭하세요.
2. 태블릿에서 다음 제목이나 페이지로 이동하고 확대·축소합니다. 허용된 문서 사이를 전환할 수도 있습니다. 메모와 타이머는 태블릿에서만 동작합니다.

| PC에서 여행 노트에만 탐색을 켠 모습 | 태블릿의 문서 이동 버튼과 타이머, 발표 메모 |
|---|---|
| [![PC에서 여행 노트에만 탐색을 켠 모습](screenshots/v1.2.6/link/pc-remote.png)](screenshots/v1.2.6/link/pc-remote.png) | [![태블릿의 문서 이동 버튼과 타이머, 발표 메모](screenshots/v1.2.6/link/tablet-remote.png)](screenshots/v1.2.6/link/tablet-remote.png) |

버튼이 반응하지 않으면 PC 편집기 창을 활성화하고 대화상자를 닫으세요. 도크에 입력 중이거나 한글 조합 중이면 입력을 마친 뒤 본문을 다시 클릭합니다.

<a id="part-9"></a>

## 10. Monitor로 로그 확인하기

1. PC에서 **모니터 (꺼짐) → 로그 파일 선택**을 누릅니다. 우선 본문을 공유하지 않고 태블릿에서 경고와 오류 건수를 확인하세요.
2. 내용이 필요할 때만 PC에서 **로그 본문 허용**을 켭니다. 태블릿에서 **받은 본문에서 검색**에 ‘저장’을 입력하면 받은 범위 안에서 해당 줄만 보입니다.
3. **일시 정지**로 멈추고 **다시 시작**으로 이어 봅니다. 확인을 마치면 PC에서 **로그 공유 중지**를 누르세요.

| PC에서 로그 본문을 공개하기 전 단계별 건수 확인 | 본문을 숨긴 채 태블릿에서 확인하는 로그 등급과 건수 |
|---|---|
| [![PC에서 로그 본문을 공개하기 전 단계별 건수 확인](screenshots/v1.2.6/link/pc-monitor-summary.png)](screenshots/v1.2.6/link/pc-monitor-summary.png) | [![본문을 숨긴 채 태블릿에서 확인하는 로그 등급과 건수](screenshots/v1.2.6/link/tablet-monitor-summary.png)](screenshots/v1.2.6/link/tablet-monitor-summary.png) |

| PC에서 선택한 로그 파일의 본문 공유를 켠 상태 | 태블릿에서 저장을 검색해 좁힌 로그 본문 |
|---|---|
| [![PC에서 선택한 로그 파일의 본문 공유를 켠 상태](screenshots/v1.2.6/link/pc-monitor.png)](screenshots/v1.2.6/link/pc-monitor.png) | [![태블릿에서 저장을 검색해 좁힌 로그 본문](screenshots/v1.2.6/link/tablet-monitor.png)](screenshots/v1.2.6/link/tablet-monitor.png) |

로그 파일은 최근 64 KiB부터 읽어 최대 512행을 보관합니다. 조건 알림은 선택한 소스를 화면에서 보고 있을 때만 동작합니다.

<a id="part-10"></a>

## 11. 전송과 보관 한도

**한 번에 파일 한 개, 최대 512 MiB**입니다. UTF-8 텍스트는 1 MiB, PC에서 직접 적는 메모는 4,096자까지입니다.

**PC 수신함**은 최대 32건, 합계 1 GiB입니다. 전송 중인 파일도 전체 크기가 포함됩니다. **휴대폰 수신함**은 현재 탭에서 최대 16건, 합계 512 MiB입니다.

**PC에서 제공하는 항목**은 기기당 최대 8건입니다. 메모는 5분 뒤, 파일은 전송 진전 없이 5분이 지나거나 제공 시작 후 30분이 지나면 만료됩니다. 미리보기만 해서는 기한이 늘어나지 않습니다.

**문서 공유**는 기기당 4개까지입니다. 큰 원문은 한 번에 최대 1 MiB씩 나눠 읽습니다. 함께 편집하는 문서는 전체가 1 MiB 이하여야 합니다.

<a id="part-11"></a>

## 12. 초안 복구와 연결 문제

### 편집하다가 입력이 멈췄어요

> **새로고침하거나 탭을 닫기 전에** 전송되지 않은 문장을 먼저 복사해 두세요. 겹치는 삭제 등으로 자동 반영이 멈출 수 있습니다.

[![편집이 멈췄을 때 태블릿에 남은 초안 확인](screenshots/v1.2.6/link/tablet-tab-recovery.png)](screenshots/v1.2.6/link/tablet-tab-recovery.png)

일반 탭에서는 **내 초안 확인**을 열고 직접 입력한 내용을 복사해 최신 원문과 비교하세요. 필요한 내용을 따로 보관한 뒤 **초안 버리기**를 눌러 잠금을 풀고 빠진 부분만 다시 입력합니다. Together에서는 원문과 제안 권한이 있다면 최신 구절을 골라 수정안을 보낼 수 있습니다.

### QR을 읽어도 번호가 보이지 않아요

PC와 같은 네트워크인지, 게스트 Wi-Fi가 기기 간 연결을 막는지 확인하세요. WebRTC는 PC의 Edge 실행 여부와 휴대폰의 브라우저 앱 권한, 해당 사이트의 로컬 네트워크 접근 권한을 각각 확인합니다. 같은 QR을 두 번 열었다면 먼저 연결된 탭을 확인하세요.

### 연결이 끊겼어요

재확인 중이라면 **연결 다시 확인**을 누르세요. 연결이 끝났다면 먼저 PC에서 실제 전송·편집 결과를 확인합니다. 초안을 보관하고, PC에서 기존 초대가 유효하면 **QR 재발급**을 누르세요. 초대가 만료됐거나 취소·거절됐다면 **기기 추가**로 새 QR을 만드세요. 전체 중지한 경우에는 연결 방식 선택부터 다시 시작합니다.

<a id="part-12"></a>

## 13. 공유 끝내기

필요한 파일을 다운로드하고 PC에서 문서를 저장하세요. 일반 탭은 **공유 종료**, Link 패널은 한 기기만 끊을 때 기기 이름 옆의 **해제**, 모두 끊을 때 **전체 중지**를 누릅니다.

[![연결 종료 뒤 태블릿에 표시되는 새 QR 안내](screenshots/v1.2.6/link/tablet-lan-end.png)](screenshots/v1.2.6/link/tablet-lan-end.png)

다른 도크로 전환해 패널을 숨겨도 패널에 연결된 모든 기기가 끊기며 다시 열어도 자동 연결되지 않습니다. 이미 복사하거나 저장한 자료와 화면 캡처는 회수할 수 없습니다.

[편집기 처음 시작하기](releases/v1.2.6.md) · [NoljaTinyEditor 소개](../README.md)
