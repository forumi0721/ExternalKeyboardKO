# External Keyboard KO

[English Version](README_en.md)

## 개요
**External Keyboard KO**는 안드로이드 기기에서 외부 키보드를 위한 다양한 트윅과 한글 입력 기능을 제공하는 간단한 키보드 앱입니다.

## 주요 기능
- **외부 키보드용 입력기:** Android 입력기 서비스로 동작하며, 외부 키보드 사용 환경에 맞춘 입력 설정을 제공합니다.
- **선택형 한글 조합 엔진:** 기본 libhangul(두벌식·세벌식 등) 또는 OpenWnn(두벌식 표준·북한 배열)을 선택할 수 있습니다.
- **선택형 영문 배열 처리:** Android 기본 또는 OpenWnn 배열 처리를 선택할 수 있습니다. QWERTY, Dvorak, Colemak을 지원하며 Workman은 Android 기본 처리에서 사용할 수 있습니다.

## 빌드

로컬 debug APK는 `./build.sh debug`, 서명된 release APK는 `./build.sh release`로 빌드합니다. Release 서명 정보는 로컬 `~/.bin/KeyStore/`에서 읽습니다. GitHub Actions는 별도 workflow에서 빌드합니다. Kotlin Gradle 의존성은 CI 저장소 조회 안정성을 위해 Maven Central 미러를 사용합니다.

## 소스 코드
소스 코드는 GitHub에서 확인할 수 있습니다: [External Keyboard KO 소스 코드](https://github.com/forumi0721/ExternalKeyboardKO-Android)

## License
이 프로젝트는 Apache License v2.0을 따릅니다. 자세한 내용은 [LICENSE](https://github.com/forumi0721/ExternalKeyboardKO-Android/blob/main/LICENSE)를 참고하세요.

이 프로젝트에 사용된 [libhangul](https://github.com/libhangul/libhangul)은 LGPL 2.1 라이선스를 따릅니다.
libhangul의 라이선스에 대한 자세한 내용은 [LGPL 2.1](https://github.com/libhangul/libhangul/blob/main/COPYING)에서 확인할 수 있습니다.

이 프로젝트에 사용된 [hanja.txt](https://github.com/libhangul/libhangul/blob/main/data/hanja/hanja.txt)는 BSD 3-Clause License를 따릅니다.
hanja.txt의 라이선스에 대한 자세한 내용은 [hanja.txt](https://github.com/libhangul/libhangul/blob/main/data/hanja/hanja.txt)에서 확인할 수 있습니다.

OpenWnn 한글 조합 엔진과 배열 테이블은 [OpenWnn Korean](https://github.com/forumi0721/openwnn-korean)에서 가져와 적용했으며 [Apache License 2.0](https://github.com/forumi0721/openwnn-korean/blob/main/MODULE_LICENSE_APACHE2)을 따릅니다. 자세한 고지는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 참고하세요.

## Credits
- [libhangul](https://github.com/libhangul/libhangul): 한글 조합 엔진 (LGPL-2.1)
- [OpenWnn Korean](https://github.com/forumi0721/openwnn-korean): Java 한글 조합 엔진 및 한글·영문 배열 테이블 (Apache-2.0)

## 설치 방법
1. **External Keyboard KO 다운로드 및 설치**
   - [Release 페이지](https://github.com/forumi0721/ExternalKeyboardKO-Android/releases)에서 최신 버전을 다운로드하여 설치합니다.

2. **키보드 활성화**
   - 언어 설정에서 **External Keyboard KO**를 활성화합니다.

3. **External Keyboard KO 설정**
   - 설정 화면에서 한글 레이아웃, 한자 입력 및 단축키 설정 등을 활성화할 수 있습니다.

## 중요 사항
- 한글 조합은 선택한 엔진(libhangul 또는 OpenWnn)에서 처리하며, 한자 사전 기능은 libhangul 기반 사전을 사용합니다.
- 한글 및 한자 입력 기능은 외부 키보드 연결 상태에서만 동작합니다.

## 문의
앱 사용 중 문제가 발생하거나 문의사항이 있으면 [Issues 페이지](https://github.com/forumi0721/ExternalKeyboardKO-Android/issues)를 통해 알려주세요.

