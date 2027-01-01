# AI Integrity Guard

[![버전 0.23.1.1](badges/ko/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![Swift 테스트 315 개 통과](badges/ko/swift.svg)](#보안-및-투명성) [![건너뜀 5](badges/ko/skips.svg)](#보안-및-투명성) [![보안 및 개인정보 보호 8/8](badges/ko/checks.svg)](#보안-및-투명성) [![macOS 공증 완료](badges/ko/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) [![보고서 서명 완료](badges/ko/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip)

[개발자 검사 및 출시 이력](#보안-및-투명성)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · **한국어** · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[사용 설명서](https://suteki.github.io/ai-integrity-guard/0.23.1.1/ko/)** · [Mac용 다운로드](https://github.com/Suteki/ai-integrity-guard/releases) · [릴리스 노트 · 0.23.1.1](NOTES.ko.md)

**AI Integrity Guard** 는 AI 코딩 에이전트의 작업을 추적하고 원하지 않는 파일 변경을 되돌릴 수 있는 macOS 앱입니다.

Guard는 에이전트이 시작되기 전에 프로젝트의 로컬 스토리지를 캡처할 수 있습니다. 에이전트이 작업을 수행하면서 변경된 파일, 실행된 도구, 그리고 연결된 위치를 실시간으로 확인할 수 있습니다. 여러 세션의 차이를 비교하고 원하는 파일만 복원할 수 있습니다.

Guard는 자체적으로 작동합니다. [Veil](https://github.com/Suteki/veil-releases)과 함께 사용하면 코드의 가리킨 복사본에서 작업을 모니터링할 수 있습니다.

![Kiro와 5명의 작업자에서 2개의 선택된 파일과 롤백 기록으로](media/ko/moonpost.gif)

*Moonpost, 비행 MP-07. 실제 Guard 화면에 가상의 액션과 교통 상황을 반영. 디모는 디스크에 5개의 파일을 변경하고 2개를 롤백합니다. CPU, 할당량 및 토큰 값은 예시입니다.*

## 설치하고 커버리지 확인

언어를 변경하려면 **설정**을 열고 상단 우측의 지구 아이콘 메뉴를 사용하세요.

1. macOS 14 이상에서 Apple 시리얼 기반의 약속된, 공증된 DMG를 열고, **AI Integrity Guard**를 앱스에 드래그하여 설치한 후 그곳에서 실행하세요. 한 번만 실행 중인 인스턴스를 유지하세요. 앱을 교체하기 전에 녹화를 완료하세요.
2. **설정 → 보호**에서 클라이언트를 연결하세요. Codex Desktop 및 CLI, Antigravity, Gemini CLI 및 Claude Code는 허브를 전송할 수 있습니다. 요청이 있을 경우 클라이언트에 신뢰를 확인한 후 새 세션을 시작하세요. 다른 도구를 사용하려면 **보호된 실행**을 선택하고 명령을 지정하세요.
3. **헬스 체크**를 열고 일시적인 파일에 대해 **복구 테스트**를 실행합니다. 롤백을 의존하기 전에 프로젝트 폴더, 저장소 예비 공간, 캡처 상태를 확인하세요. 단순히 연결된 훅만 존재한다고 해서 스크린샷이 존재한다고 할 수는 없습니다.

[에이전트 연결](media/ko/protection.png) · [세션 기록](media/ko/history.png) · [실시간 활동](media/ko/activity.png)

## 오프라인 모드

**설정 → 개인정보**를 열어 Mac에서 어떤 정보가 저장되고, 앱이 연결될 때 어떤 동작이 발생하는지, 그리고 설치된 버전을 확인하는 방법을 확인할 수 있습니다. **오프라인 모드**를 켜면 업데이트 확인, 다운로드, 원격 무결성 검사 및 피드백 작업이 일시 중단됩니다. 로컬 서명 검증은 여전히 가능합니다. Guard는 또한 위협 목록 갱신, IP 조회 및 관리된 터널을 통한 새 연결을 일시 중단합니다.

각 앱에서 별도로 활성화하세요. 다른 애그넷, 브라우저 또는 시스템 서비스를 격리하지 않습니다. 업데이트를 받기 위해 다시 비활성화하세요.

## 보안 및 투명성

개발자가 Swift 테스트를 실행하고 건너뛴 테스트 수를 별도로 표시합니다. 8개 검사 항목은 Swift 코드 분석, 소스 파일과 Git 기록에 남은 비밀 정보, 의존성의 알려진 취약점, 민감한 API 호출의 변경 사항, 개인정보 보호 매니페스트, 격리 환경에서의 CLI 및 MCP 동작, Apple 서명 및 공증을 포함합니다.

개발자 검사는 명시된 빌드와 시나리오에 한정됩니다. 암호화된 통신 내용은 검사하지 않았으며 다른 작업에서 데이터가 전송될 가능성을 배제할 수 없습니다. 독립 기관의 인증을 의미하지 않습니다.

| 버전 | 빌드 | Swift 테스트 · 개 통과 | 건너뜀 | 보안 및 개인정보 보호 | 보고서 |
|---|---:|---:|---:|---:|---|
| [0.23.1.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.1.1) | 83 | 315 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/guard-privacy-0.23.1.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.1.1/Audit-Summary-0.23.1.1.pdf) |
| [0.23.0.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.23.0.1) | 79 | 309 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/guard-privacy-0.23.0.1.zip) · [PDF](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.23.0.1/Audit-Summary-0.23.0.1.pdf) |
| [0.22.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.22.1.0) | 77 | · | · | · | 공개된 보고서 없음 |

PDF는 두 앱의 결과를 요약합니다. ZIP에는 이 앱의 서명된 보고서가 들어 있습니다.

0.23.0.1의 Swift 테스트 수는 최종 테스트 로그를 기준으로 합니다. PDF에는 두 앱의 결과가 요약되어 있으며 ZIP에는 8개 검사의 서명된 보고서가 들어 있습니다.

### 설치 프로그램을 확인하세요

DMG 및 `guard-privacy-0.23.1.1.zip`를 같은 릴리스에서 다운로드하세요. ZIP 파일을 DMG 옆에 추출하세요. 폴더에는 서명된 PDF 및 JSON 보고서, 소프트웨어 목록, 그리고 자체 검증 도구가 포함되어 있습니다. 공개 키 식별자에 대해 별도의 신뢰할 수 있는 채널을 통해 확인하세요. 터미널에서 `verify.py`를 포함하는 폴더를 열고, Python 3.10 이상으로 다음 명령을 실행하세요.

```sh
python3 -B verify.py ../AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg . --trusted-key-sha256 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5
```

## 로트를 유지하고 연료 변경을 되돌립니다.

Moonpost 디모에서 에이전트이 배달 경로를 개선하면서 연료 보유량을 줄리고 디버그 파일을 남깁니다. 새 경로를 유지하고 두 가지 원하지 않은 변경 사항을 되돌립니다.

[Moonpost 다운로드](examples/moonpost-guard.zip)를 실행하여 새 폴더에 압축을 풉니다. 모델 계정이 필요하지 않습니다. 포함된 README 파일에는 복사 명령어를 설명하고 있습니다.

1. **⌘N**을 누르고, `Moonpost/Before`만 선택한 후, **Custom command**을 선택하고 다음 줄을 입력합니다.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. **실행 준비**를 선택합니다. 경로와 초기 스냅샷을 확인하고 **실행**을 선택합니다. [세션](media/ko/session.png)을 열고 [파일 차이](media/ko/files.png)를 확인하세요. 소포 48개와 경유지 3곳이 있지만 예비 연료는 5%뿐입니다.
3. `flight.json` 및 `debug.trace`만 선택하고 **예시 롤백… → 안전**을 클릭합니다. 하나의 대체와 하나의 삭제가 예상됩니다. 다른 경로가 나타나면 취소하세요.
4. **롤백 · 2**을 선택합니다. [롤백 기록](media/ko/result.png)을 확인합니다. 보존 비율이 20%로 돌아왔습니다. 추적 기록은 사라졌습니다. 경로, 지도, 테스트는 그대로 유지됩니다.

![파일 하나 교체 및 하나 삭제를 보여 주는 안전 모드 미리보기](media/ko/rollback.png)

또는 [Agent Pulse에서 실시간 배치를 검토](media/ko/batch.png)할 수 있습니다. 여러 개의 실행을 선택하려면 **세션 기록**에서 그들을 선택하고 복합 미리보기를 확인하세요. 안전 모드는 충돌, 간격, 그리고 확신 없는 소유를 건너뜁니다. 다른 정책을 선택하기 전에 중복된 편집이 있는지 확인하세요. 여러 에이전트를 포함한 작업을 시작하기 전에 복구 점을 생성하세요.

## 작업을 계속하세요.

![Kiro, RTK, 익명화 도구 및 Agent Pulse의 다섯 작업 브랜치](media/ko/tree.png)

**Agent Pulse**에서 노드의 부모, 관찰된 활동, 시간 및 제공된 파일 또는 네트워크 세부 정보를 열 수 있습니다. 재현 기록에서는 Kiro가 RTK와 암호화 장치를 통해 Codex, Antigravity, Claude Code 및 두 개의 로컬 작업자인 Qwen3과 Qwen4로 위임됩니다. 다운로드 가능한 연습은 단일 로컬 명령어를 사용합니다.

- 프로세스별 [리소스 사용량](media/ko/resources.png)을 비교하세요. 타임라인에서 작업이 겹친 시간을 확인하거나 대상별로 연결을 그룹화할 수 있습니다. 사용하지 않는 보기는 설정에서 숨기세요.
- [통계](media/ko/statistics.png)에서 달력은 에이전트와 모델별로 필터링할 수 있습니다. 색상은 리더를 나타내며, 강도는 총 활동을 나타냅니다. 입력, 캐시된 토큰, 출력 및 보고된 퀀타임을 비교할 수 있습니다. RTK 절감 값은 측정이 존재할 경우 추정된 값이며, 값이 누락되면 Guard가 해당 값을 기록하지 못했음을 의미합니다.
- [flagged activity](media/ko/suspicious.png) 및 [skills](media/ko/skills.png)을 검토하세요. 다운로드가 바로 해석기에 전달된 경우 조사가 필요합니다. 기술을 제거하기 전에 소스, 파일 및 호출자들을 점검하세요. 경고만으로는 의도를 입증할 수 없습니다.

## 진행할 수 있는 요청을 선택합니다.

![부정확한 하위 도메인 요청은 부모 도메인과 일치](media/ko/prompt.png)

**보안 → 애그넷 방화벽**에서 **스마트 보호**를 선택합니다. **보안 → 리스크 목록**에서 **질문**을 선택합니다. [목표 목록](media/ko/threats.png)을 열고 `orbit.example`을 추가한 후, 지원되는 도구 호출에 대한 프롬프트 정책을 설정합니다. 이 예제에서는 `data.orbit.example`이 규칙과 일치합니다. 이 세션 동안 호출을 차단하거나 허용하거나, 저장된 규칙을 통해 허용할 수 있습니다. 더 이상 필요하지 않으면 예외를 제거합니다.

- **모니터링**으로 일치 항목을 관찰하고 **먼저 묻기**로 알 수 없는 대상을 검토하세요. **잠금**을 사용하면 보호 범위 내 요청 중 명시적으로 허용된 요청만 통과합니다. 규칙의 호스트, 포트, 에이전트 및 기간을 지정하세요. **파일** 메뉴에서 목록을 가져오거나 내보낼 수 있습니다. URL에서는 호스트만 사용합니다. 선택 사항인 HaGeZi 목록은 적용하거나 자동 갱신을 켜기 전에 검토하세요.
- 호환 가능한 보호된 명령을 사용하려면 **HTTPS 관리**를 활성화합니다. 클라이언트는 인증된 CONNECT 프록시가 필요합니다. [연결 종료](media/ko/connection.png)는 관리된 흐름을 종료합니다. 차단 규칙을 추가하여 새로운 보호된 연결을 방지합니다. 그림은 시뮬레이트된 흐름을 사용합니다.
- [파일 및 폴더 규칙](media/ko/access.png)을 별도로 확인하세요. 에이전트를 실행하기 전에 [현재 보호 모드](media/ko/firewall.png)를 확인하세요.

**이 빌드에는 시스템 수준의 네트워크 필터가 없습니다.** 규칙은 지원되는 클라이언트 훅과 관리형 터널에 적용됩니다. 다른 트래픽은 통과할 수 있습니다. 회사의 보안 도구, VPN 및 기기 관리 설정을 유지하세요.

## Veil와 연결하기

Veil에서 마스크된 복사본을 준비하고, Guard 보호를 활성화한 후 Agent Pulse에서 세션을 확인합니다. [Handoff 검토](media/ko/handoff.png)를 통해 보고된 명령, 원본에 접근하려는 시도, 그리고 거부 사항을 확인합니다. 별도의 Codex 예제에서는 세 명령, 원본에 접근하려는 한 시도, 그리고 한 번의 거부가 기록되어 있습니다. 접근 횟수는 클라이언트가 보고한 경로에 따라 달라질 수 있습니다. Veil에서 복원된 이름을 검토하고 제안을 별도로 저장합니다. 자신의 저장소에 어떤 내용을 커밋할지 결정합니다.

## 터미널 및 MCP

실행되는 채널을 소유하고 있는 실행 파일을 사용합니다. 이 명령들은 등록, 저장 및 복구를 확인합니다.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

**설정 → 건강 점검 → MCP 설정**에서 MCP 클라이언트를 선택하고 연결 전에 구성 설정을 확인하세요. 클라이언트를 재시작한 후 `guard_preflight`를 요청하세요. 작업 흐름 접근은 필요할 때만 활성화하세요. 보안 시작은 로컬 승인과 완전한 기준이 필요하며, Guard는 90초 동안 결정할 수 있도록 합니다. 보고서 미리 보기에서 PDF 또는 TXT 형식의 보고서를 내보내세요.

## 복구 경로를 유지하세요

긴 작업을 시작하기 전에 **복원 지점**에서 폴더의 현재 상태를 저장하세요. **설정 → 저장 공간**에서 보관 기간과 여유 공간을 확인하거나 외부 저장 장치를 선택하세요. 예약된 스냅샷을 만들려면 Guard가 실행 중이어야 합니다. Time Machine 백업도 별도의 복구 수단입니다.

**데이터 관리…**를 사용하여 암호화된 이력을 내보내고, 키를 별도로 보관하세요. 아카이브를 확인한 후에 삭제하기 전에 반드시 검증하세요. 신뢰할 수 있는 아카이브만을 임포트하세요. 보고서를 작성할 경우, 공유하고자 하는 섹션만 선택하세요. 전체 이력을 내보내지 말고, 원하는 부분만 공유하세요.

## 롤백에 의존하기 전에

- 정확한 프로젝트에 대해 **스냅샷 준비됨**을 확인하세요. 저장 공간이 부족하거나 권한이 부족하거나 폴더가 사용할 수 없는 경우, 단지 활동 기록만 남습니다. 독립적인 백업을 유지하세요.
- 폴더 스토리지 캡처는 숨겨진 파일과 자격 증명을 포함할 수 있습니다. 내보낸 아카이브를 보호하세요. 공유 전 보고서를 확인하세요. 기록 삭제는 복구를 위한 버전을 제거할 수 있습니다.
- 같은 폴더에서 다른 프로세스가 수행한 변경 사항은 같은 차이를 보여줄 수 있습니다. 롤백은 업로드된 데이터를 되돌릴 수 없으며, 원격 API 호출을 취소하거나 전체 Mac을 복구할 수 없습니다.
- 연결은 여러 요청을 수용할 수 있습니다. 암호화된 트래픽, 자식 프로세스 및 외부 도구는 지원되는 훅을 통해 부분적으로만 관찰될 수 있습니다. 원본과의 연결이 절대적으로 필요하지 않은 작업은 별도의 게스트를 사용하여 수행해야 합니다.
