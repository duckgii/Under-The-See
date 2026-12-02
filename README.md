<div align="center">

# Under-The-See

**다이버를 위한 커뮤니티 앱을 목표로 시작한 iOS + watchOS 프로젝트**

![Swift](https://img.shields.io/badge/Swift_5-F05138?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white)
![UIKit](https://img.shields.io/badge/UIKit-2396F3?style=flat-square&logo=apple&logoColor=white)
![watchOS](https://img.shields.io/badge/watchOS_11.5-000000?style=flat-square&logo=apple&logoColor=white)
![iOS](https://img.shields.io/badge/iOS_18.5-000000?style=flat-square&logo=ios&logoColor=white)
![Xcode](https://img.shields.io/badge/Xcode-147EFB?style=flat-square&logo=xcode&logoColor=white)

</div>

> 2025년 6월에 저장소를 만들고 8월에 Apple Watch 다이빙 화면의 첫 시안을 올렸습니다. 아직 초기 단계입니다.

## 소개

다이빙 커뮤니티 앱을 목표로 시작한 프로젝트입니다. 첫 작업으로 Apple Watch에서 수심, 다이빙 시간, 수온을 한 화면에 보여 주는 레이아웃을 만들었습니다.

## 현재 구현된 것

| 타깃 | 상태 |
|:--|:--|
| `diving_v3 watch Watch App` (watchOS) | SwiftUI로 다이빙 화면 레이아웃을 잡았습니다. 수치는 아직 고정값입니다. |
| `diving_v3` (iOS) | Xcode 기본 템플릿(UIKit, Storyboard) 상태로, 화면은 아직 없습니다. |

### Apple Watch 다이빙 화면 (`ContentView.swift`)

`GeometryReader`로 워치 화면 높이를 나눠 세 구역을 배치했습니다.

| 구역 | 높이 | 내용 |
|:--|:--:|:--|
| 상단 | 40% | 다이빙 동작 이미지(`DivingMotion`) |
| 중단 | 20% | 원과 캡슐 모양 배지 3개: 수심 `52m`, 시간 `5:00`, 수온 `25°C` |
| 하단 | 30% | 캡슐 안에 `Dive Time 32:22`, `Depth 18.6m` |

화면 크기에 비례해 간격과 여백을 계산하기 때문에 워치 크기가 달라도 같은 비율로 보입니다. 표시되는 숫자는 레이아웃 확인용 예시 값이고, 센서 연동은 아직 하지 않았습니다.

## 실행

1. Xcode에서 `diving_v3.xcodeproj`를 엽니다.
2. 워치 화면은 `diving_v3 watch Watch App` 스킴을 고르고 Apple Watch 시뮬레이터에서 실행하거나, `ContentView.swift`의 `#Preview`로 바로 볼 수 있습니다.
3. iOS 앱은 `diving_v3` 스킴으로 실행합니다.

## 파일 구조

```
diving_v3/                         iOS 앱 (AppDelegate, SceneDelegate, ViewController, Storyboard)
diving_v3 watch Watch App/
  ContentView.swift                다이빙 화면 레이아웃
  diving_v3_watchApp.swift         watchOS 앱 진입점
  Assets.xcassets/DivingMotion     다이빙 동작 이미지
diving_v3Tests/, diving_v3UITests/ 테스트 타깃 (기본 템플릿)
diving_v3.xcodeproj/               Xcode 프로젝트
```
