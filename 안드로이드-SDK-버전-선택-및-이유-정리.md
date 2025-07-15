# 📱 Android SDK 버전 선정 및 사유 정리

---

## 🎯 `minSdkVersion`: `Android 9 (API level 28)`

### ✅ 선정 사유

1. **Kakao Maps SDK 최소 요구 사항 충족**
    - [공식 문서](https://apis.map.kakao.com/android_v2/docs/) 기준, **Android 6.0(API 23) 이상 지원**
    - Android 9은 이를 충족하며, Kakao Maps SDK 활용에 문제가 없음

2. **포그라운드 서비스 관련 기능 확보**
    - Android 9부터 `ForegroundServiceType` 선언 없이도 포그라운드 서비스를 실행 가능
    - **향후 러닝 측정 기능**(ex. 위치 기반 트래킹 등) 도입 시 **서비스 제약을 덜 받음**
    - Android 10(API 29)부터 포그라운드 서비스 제약이 많아지므로, 초기 개발 단계에선 28이 유연함

---

## 🚀 `targetSdkVersion`: `Android 15 (API level 35)`

### ✅ 선정 사유

1. **Google Play 최신 정책 대응**

    > 2025년 8월 31일부터, 최신 Android 출시로부터 1년 이내의 API 수준을 타겟팅하지 않으면 앱을 업데이트할 수 없음  
    📎 [공식 정책 참고](https://developer.android.com/google/play/requirements/target-sdk)
