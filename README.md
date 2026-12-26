# M02 울트라 × Gemini 안드로이드 프로젝트

이 압축 파일은 **M02 울트라(명이 울트라) × Gemini** 웹 앱을 Android WebView 앱으로 감싸서 바로 APK로 빌드할 수 있는 Android Studio 프로젝트입니다.

## 방법 1: Android Studio에서 직접 APK 빌드
1. 압축을 풀고 **Android Studio**에서 `m02_ultra_gemini_android` 폴더를 엽니다.
2. Gradle 동기화가 끝나면 상단 메뉴에서 **Build → Build Bundle(s) / APK(s) → Build APK(s)**를 클릭합니다.
3. 완료 알림의 `locate`를 누르면 `app/build/outputs/apk/debug/app-debug.apk` 파일이 생성됩니다.
4. 스마트폰으로 옮겨 설치하세요.

## 방법 2: Android Studio 없이 GitHub Actions로 자동 빌드
1. GitHub에 새 저장소(Repository)를 만들고 압축 해제한 파일들을 업로드합니다.
2. **Actions** 탭 → **Build Android APK** → **Run workflow**를 실행합니다.
3. 빌드가 끝나면 하단 **Artifacts**에서 `M02UltraGemini-debug-apk`를 다운로드해 압축을 풀면 APK 파일을 얻을 수 있습니다.

## 참고
- 포함된 권한: `CAMERA`, `RECORD_AUDIO`, `INTERNET`, `BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN`
- 앱 UI 파일 위치: `app/src/main/assets/index.html` (수정 후 다시 빌드하면 바로 반영됩니다)
- **'자기야' 호출어 상시 백그라운드 대기**와 **실제 M02 울트라 하드웨어 Bluetooth/Wi-Fi 통신**은 기기 제조사 프로토콜/SDK가 필요하므로, 현재는 웹 앱의 Web Speech/WebRTC API 기반 하이브리드 래퍼로 구성되어 있습니다.
