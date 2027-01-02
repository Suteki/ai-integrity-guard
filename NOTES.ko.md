# AI Integrity Guard 0.25.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · **한국어** · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[사용 설명서](https://suteki.github.io/ai-integrity-guard/0.25.1/ko/)** · [README](README.ko.md)

AI Integrity Guard는 AI 코딩 에이전트의 작업을 추적하고 원하지 않는 파일 변경을 되돌릴 수 있는 macOS 앱입니다.

## 0.25.1 신규 기능

- Veil → **개인정보 보호 검사 → 프로젝트 제외 항목 → .gitignore 규칙 적용** · 하위 폴더와 Git이 추적 중인 파일에도 적용됩니다. 해당 파일도 검사하려면 이 옵션을 해제하세요.

## 보안 및 개인정보 보호 검사

**테스트** · 452 개 통과 · 5 건너뜀

**보안 및 개인정보 보호** · 8/8 · `guard-privacy-0.25.1.zip`

## 세션을 추적하세요

- Codex, Antigravity, Gemini CLI 또는 Claude Code와 연결하십시오. 맞춤 명령을 위해 Protected Run을 사용하십시오.
- Agent Pulse에서 프로세스, 도구 및 연결을 추적합니다. 지정된 기술과 의심스러운 활동을 검토하고, 보고된 토큰 사용량과 RTK 추정치를 비교합니다.
- 지원되는 네트워크 호출 전에 질문하거나 목적지를 차단할 수 있습니다. 규칙은 지원되는 훅과 관리되는 HTTPS 터널을 포함합니다. 이 빌드에는 시스템 네트워크 필터가 없습니다.
- 하나 이상의 세션에서 롤백을 미리 확인하거나 PDF 또는 TXT 보고서를 내보내거나, Veil과 연동하여 숨긴 복사본을 모니터링할 수 있습니다.

## 실행 중인 작업 제어

- 스크린샷 및 롤백 준비 과정에서 현재 진행 단계와 지나간 시간을 표시합니다. 복원이 시작되기 전에 취소 또는 Esc를 누르십시오. Guard는 복원이 시작되면 일지 커밋 또는 파일 복원을 완료합니다.
- 보호된 CLI 또는 MCP 시작은 완전한 기준과 로컬 결정이 90초 이내에 필요합니다. 연결이 끊긴 경우 요청이 취소됩니다.
- Time Machine 대기를 취소하면 Guard를 다시 사용할 수 있습니다. macOS에서는 백업이 계속될 수 있습니다. 다른 에이전트의 기록은 유지됩니다.

## 시도해보세요

[Moonpost](examples/moonpost-guard.zip)로 파일 변경 다섯 건을 추적하고 그중 두 건만 되돌리세요. 가이드에는 대상 주소 규칙, 주의가 필요한 스킬, Veil 연동 방법도 나와 있습니다.

## 언어

인터페이스, 경고 메시지, 보고서, 가이드 및 Moonpost 디모는 15개의 언어로 제공됩니다. 이 페이지 상단의 링크를 통해 언어를 변경할 수 있습니다.

## 설치

Apple 시리얼 기반에서 macOS 14 이상에서 개발자 ID DMG를 사용합니다. 녹화를 먼저 완료하세요. 앱은 0.25.1를 표시합니다. 다운로드는 자동 업데이트를 위해 네 부분으로 구성된 버전 0.25.1.0를 사용합니다. 다운로드 폴더에 있는 이미지를 인접한 채크섬 파일과 함께 확인하세요.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.1.0-arm64-DeveloperID.dmg.sha256
```

설치 후 무료 스페이스와 스토리지 캡처 범위를 확인하세요. 활동 로그만으로 파일을 복원할 수 없습니다.
