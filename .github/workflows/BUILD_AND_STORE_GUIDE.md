# 좋은마트습관 — 안드로이드 APK & 애플 앱스토어 빌드 가이드

이 프로젝트는 **Capacitor 6 + PWA** 구조로, 하나의 코드베이스에서 **안드로이드 APK/AAB**와 **애플 iOS 앱스토어** 앱을 모두 빌드할 수 있습니다.

---

## 방법 1. 안드로이드 스튜디오 없이 3분 만에 APK 파일 받기 (초보자 추천)
1. 무료 **GitHub(github.com)** 계정에 새 저장소(Repository)를 만들고 이 폴더의 모든 파일을 업로드합니다.
2. 상단 **Actions** 탭 → **Build Android APK (GoodMartHabit)** → **Run workflow**를 클릭합니다.
3. 약 2~3분 후 빌드가 끝나면 하단 **Artifacts**에서 **`GoodMartHabit-Android-APK`**를 다운로드해 안드로이드 폰에 바로 설치할 수 있습니다.

## 방법 2. PC(Windows/Mac)에서 직접 빌드하기
사전 설치: Node.js (v20+), Android Studio (안드로이드용), Xcode (Mac 전용 iOS용)

```bash
# 1. 패키지 설치
npm install

# 2. 안드로이드 프로젝트 생성 및 열기
npx cap add android
npx cap sync android
npx cap open android
# → Android Studio에서 Build > Generate Signed Bundle / APK 실행

# 3. 애플 iOS 프로젝트 생성 및 열기 (Mac 전용)
npx cap add ios
npx cap sync ios
npx cap open ios
# → Xcode에서 Apple Developer 서명 후 Product > Archive → App Store Connect 업로드
```

## 방법 3. 앱스토어 심사 없이 스마트폰에 바로 앱처럼 설치 (PWA)
`www/` 폴더를 무료 정적 호스팅(Cloudflare Pages, Vercel, Netlify, GitHub Pages)에 올린 뒤:
- **안드로이드 크롬**: 우측 메뉴(⋮) → **홈 화면에 추가 / 앱 설치**
- **아이폰 사파리**: 하단 공유 버튼 → **홈 화면에 추가**

## 수익화(광고 · PRO 인앱결제) 연동 포인트
- **Google AdMob 광고**: `@capacitor-community/admob` 플러그인을 추가하고 `www/index.html`의 `#adBanner` 영역에 배너 광고 ID를 연결합니다.
- **PRO 인앱결제**: RevenueCat(`@revenuecat/purchases-capacitor`)을 연동해 결제 완료 시 `state.isPro = true`를 활성화하면 광고가 즉시 숨겨집니다.
