[English](readme.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

# zian - 로컬 우선 오프라인 음성 입력 도구

PC **v0.9.8.0**: [공식 웹사이트 다운로드](https://ziansoft.com) · [업데이트 내역](CHANGELOG.md). 모바일 ZianLink는 v0.9.5.0을 유지합니다([iOS IPA](https://github.com/sipeter/zian_public/releases/tag/v0.9.5.0)).

> 음성을 사용자의 기기에 그대로 보관합니다.
>
> 어떤 입력란에서든 말로 바로 입력하고, 스마트폰을 PC의 무선 마이크로 사용할 수도 있습니다.

## 제품 소개

zian ([ziansoft.com](https://ziansoft.com))은 Windows용 로컬 음성 입력 및 전사 도구입니다.

음성 인식은 PC에서 실행되며 클라우드 음성 인식 서비스에 의존하지 않습니다. 문서 작성, 채팅, 코드 입력, 긴 오디오 및 동영상 파일 전사에 사용할 수 있습니다.

Android 및 iOS용 ZianLink를 사용하면 스마트폰을 로컬 네트워크로 PC에 연결하여 Zian의 무선 마이크로 사용할 수 있습니다.

## 주요 기능

- **로컬 음성 입력**: 기본적으로 `CapsLock`을 누른 채 말하고 키를 놓으면 현재 창에 텍스트가 입력됩니다. 단축키는 변경할 수 있습니다.
- **4가지 로컬 인식 모델**: SenseVoice가 기본 제공되며 FunASR Nano, Qwen3-ASR 0.6B / 1.7B를 추가로 설치할 수 있습니다. CPU 및 NVIDIA GPU 버전을 제공합니다.
- **모델 관리**: 설정에서 모델 다운로드, 오프라인 ZIP 가져오기, 무결성 검사 및 삭제가 가능합니다. 앱 업데이트 시 별도 모델 폴더는 유지됩니다.
- **입력 교정 및 로컬 규칙**: 최근 입력을 빠르게 수정하고 반복되는 교정을 로컬 규칙으로 저장할 수 있습니다. 가장 최근 문장도 다시 불러올 수 있습니다.
- **zian Scribe**: 오디오 및 동영상 파일 전사, 일괄 처리, 진행률 표시, 결과 미리보기 및 내보내기를 지원합니다.
- **ZianLink 스마트폰 마이크**: Android 휴대전화나 iPhone을 LAN을 통해 PC 마이크로 사용할 수 있습니다. Android는 길게 눌러 녹음과 탭 녹음을 지원합니다.
- **유연한 텍스트 입력 방식**: 편집기, 채팅 앱, 게임에 따라 클립보드 붙여넣기 또는 키보드 입력 시뮬레이션을 선택할 수 있습니다.
- **선택형 문장 정리**: 문장 부호 처리, 사용자 지정 규칙, AI 보조 다듬기를 필요할 때 사용할 수 있습니다.
- **사용자 요청 방식 업데이트 확인**: 사용자가 직접 실행할 때만 업데이트를 확인하며 백그라운드에서 자동으로 확인하지 않습니다.

## 개인정보 보호

Zian의 음성 인식 코어는 로컬에서 실행되며 클라우드 인식을 위해 녹음이나 전사 내용을 업로드하지 않습니다.

라이선스 활성화, 사용자가 시작한 업데이트 확인, 선택형 모델 다운로드는 인터넷에 접속할 수 있습니다. 스마트폰 마이크 음성은 로컬 네트워크로 전송되며 PC의 로컬 모델에서 처리됩니다.

## 지원 플랫폼

### Windows

- Windows 10 / 11 64비트
- CPU 및 NVIDIA GPU 버전
- Windows 설치 프로그램(전체 설치 파일은 [공식 웹사이트](https://ziansoft.com)에서 제공, 앱 내 온라인 업데이트 지원)
- 8 GB 이상의 메모리 권장
- .NET Framework 4.7.2 이상

### Android - ZianLink

- Android 휴대전화를 PC용 Zian의 무선 마이크로 사용
- 길게 눌러 녹음 및 탭 녹음
- Google Play 또는 [공식 웹사이트](https://ziansoft.com) APK로 배포

### iOS - ZianLink

- iPhone을 PC용 Zian의 무선 마이크로 사용
- 녹음 제어 및 입력 완료 피드백
- IPA는 [v0.9.5.0 Release](https://github.com/sipeter/zian_public/releases/tag/v0.9.5.0)에서 제공(설치 전 서명 필요)

## 빠른 시작

1. [공식 웹사이트](https://ziansoft.com)에서 PC에 맞는 CPU 또는 GPU 전체 설치 프로그램을 다운로드합니다.
2. 설치 프로그램을 실행하여 설치를 완료합니다.
3. `Zian.exe`를 실행하고 시스템 트레이 아이콘이 나타날 때까지 기다립니다.
4. 입력란을 선택하고 `CapsLock`을 누른 채 말한 다음 키를 놓아 텍스트를 입력합니다.
5. 스마트폰 마이크를 사용하려면 PC에서 ZianLink를 활성화하고 스마트폰으로 연결합니다.

## 다운로드 및 커뮤니티

- 공식 웹사이트: https://ziansoft.com
- Discord: https://discord.gg/tQqecuFW
- 중국어 사용자를 위한 QQ 그룹: 1034895071

## 라이선스

Zian은 상용 소프트웨어입니다. **설정 → 라이선스 관리**에서 라이선스를 활성화할 수 있습니다.

Zian에서 사용하는 오픈 소스 구성 요소의 라이선스는 애플리케이션 패키지의 `THIRD-PARTY-NOTICES.txt`를 참조하십시오.

---

Copyright © 2026 Zian. All Rights Reserved.
