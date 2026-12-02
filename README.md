<div align="center">

# Under-The-See

**다이버를 위한 커뮤니티 앱을 목표로 시작한 iOS + watchOS 프로젝트**

![Swift](https://img.shields.io/badge/Swift_5-F05138?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white)
![UIKit](https://img.shields.io/badge/UIKit-2396F3?style=flat-square&logo=apple&logoColor=white)
![watchOS](https://img.shields.io/badge/watchOS_11.5-000000?style=flat-square&logo=apple&logoColor=white)
![iOS](https://img.shields.io/badge/iOS_18.5-000000?style=flat-square&logo=ios&logoColor=white)
![Xcode](https://img.shields.io/badge/Xcode-147EFB?style=flat-square&logo=xcode&logoColor=white)

<img src="https://github.com/user-attachments/assets/c37b523b-3426-4f62-ad1e-a4f2e0c974f0" width="220" alt="Apple Watch 시뮬레이터에서 실행한 다이빙 화면">

</div>

> 2025년 6월에 저장소를 만들고 8월에 Apple Watch 다이빙 화면의 첫 시안을 올렸습니다. 아직 초기 단계입니다.

## 소개

다이빙 커뮤니티 앱을 목표로 시작한 프로젝트입니다. 첫 작업으로 Apple Watch에서 수심, 다이빙 시간, 수온을 한 화면에 보여 주는 레이아웃을 만들었습니다.

## 현재 구현된 것

| 타깃 | 상태 |
|:--|:--|
| `diving_v3 watch Watch App` (watchOS) | SwiftUI로 다이빙 화면 레이아웃을 잡았습니다. 수치는 아직 고정값입니다. |
| `diving_v3` (iOS) | Xcode 기본 템플릿(UIKit, Storyboard) 상태로, 화면은 아직 없습니다. 빌드하면 워치 앱이 iOS 앱 안에 함께 들어갑니다. |

### Apple Watch 다이빙 화면 (`ContentView.swift`)

`GeometryReader`로 워치 화면 높이를 나눠 세 구역을 배치했습니다.

| 구역 | 높이 | 내용 |
|:--|:--:|:--|
| 상단 | 40% | 다이빙 동작 이미지(`DivingMotion`) |
| 중단 | 20% | 원과 캡슐 모양 배지 3개: 수심 `52m`, 시간 `5:00`, 수온 `25°C` |
| 하단 | 30% | 캡슐 안에 `Dive Time 32:22`, `Depth 18.6m` |

화면 크기에 비례해 간격과 여백을 계산합니다. 표시되는 숫자는 레이아웃 확인용 예시 값이고, 센서 연동은 아직 하지 않았습니다.

---

## 실행 가이드

Mac과 Xcode가 있어야 합니다. 실제 기기 없이 시뮬레이터에서 실행할 수 있습니다. 아래 터미널 화면과 시뮬레이터 화면은 GitHub Actions의 macOS 러너(Xcode 26.3)에서 이 저장소를 받아 실제로 빌드하고 실행한 결과입니다.

### 준비물

| 항목 | 내용 |
|:--|:--|
| 운영체제 | macOS |
| Xcode | App Store에서 설치. 프로젝트가 Xcode 16에서 도입된 폴더 동기화 방식을 써서 Xcode 16 이상이 필요합니다. |
| 시뮬레이터 | watchOS 11.5 이상, iOS 18.5 이상 (Xcode가 처음 실행될 때 받습니다) |
| Apple 계정 | 시뮬레이터 실행에는 필요 없습니다. 실제 iPhone, Apple Watch에 설치할 때만 필요합니다. |

Xcode를 처음 열면 아래처럼 받을 구성 요소를 고르는 창이 뜹니다. **iOS**와 **watchOS**에 체크하고 `Download & Install`을 누릅니다. 용량이 커서 시간이 꽤 걸립니다.

<img src="https://github.com/user-attachments/assets/2118c6cd-178e-46c2-ac79-b80524970d4b" width="640" alt="Xcode 첫 실행 구성 요소 선택 창">

설치가 끝나면 터미널에서 Xcode 버전을 확인합니다.

```bash
xcodebuild -version
```

<img src="https://github.com/user-attachments/assets/603d468c-04ea-4860-9058-cc6362d5a759" width="640" alt="Xcode 버전 확인">

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/Under-The-See.git
cd Under-The-See
ls
```

<img src="https://github.com/user-attachments/assets/edde41b8-fd47-4987-9bd7-5ebe336bde98" width="640" alt="코드 받기">

`diving_v3.xcodeproj`와 앱 폴더들이 보이면 됩니다.

<img src="https://github.com/user-attachments/assets/292d86b3-72ad-4dc6-a427-9337240337e6" width="640" alt="폴더 구성">

프로젝트에 어떤 스킴이 있는지 확인합니다. `diving_v3`(iOS)와 `diving_v3 watch Watch App`(워치) 두 개가 나옵니다.

```bash
xcodebuild -list -project diving_v3.xcodeproj
```

<img src="https://github.com/user-attachments/assets/1949853c-fd6a-4b6b-b0ab-1f13f96d0d9c" width="640" alt="타깃과 스킴 목록">

### 2단계 (방법 A). Xcode에서 실행하기

1. Finder에서 `diving_v3.xcodeproj`를 더블클릭하거나 터미널에서 `open diving_v3.xcodeproj`로 엽니다.
2. 창 위쪽 가운데의 스킴 메뉴에서 **`diving_v3 watch Watch App`**을 고릅니다.
3. 바로 오른쪽 실행 대상 메뉴에서 **Apple Watch** 시뮬레이터(예: Apple Watch Series 10 (46mm))를 고릅니다.
4. 왼쪽 위 ▶ 버튼(또는 `⌘R`)을 누릅니다. 빌드가 끝나면 시뮬레이터가 열리고 다이빙 화면이 뜹니다.
5. iOS 앱은 스킴을 **`diving_v3`**로 바꾸고 iPhone 시뮬레이터를 골라 같은 방법으로 실행합니다.
6. 시뮬레이터를 띄우지 않고 화면만 보고 싶으면 `diving_v3 watch Watch App/ContentView.swift`를 열고 오른쪽 캔버스의 `#Preview`를 봅니다(`⌥⌘↩`로 캔버스 열기).

> 실제 기기에 설치하려면 타깃의 `Signing & Capabilities`에서 본인 Apple 계정의 Team을 고르고, 번들 ID를 겹치지 않게 바꿔야 합니다. 시뮬레이터 실행에는 필요 없습니다.

### 2단계 (방법 B). 터미널에서 빌드하고 실행하기

Xcode 화면을 쓰지 않고 명령어로 같은 과정을 할 수 있습니다. 아래 순서가 그대로 캡처한 과정입니다.

**① 워치 앱 빌드**

```bash
xcodebuild -project diving_v3.xcodeproj -scheme "diving_v3 watch Watch App" \
  -destination "generic/platform=watchOS Simulator" \
  -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
```

로그가 1,000줄 넘게 지나가고, 마지막에 `** BUILD SUCCEEDED **`가 나오면 성공입니다. 결과물은 `build/Build/Products/Debug-watchsimulator/` 아래에 생깁니다.

<img src="https://github.com/user-attachments/assets/e1c1a98a-a33c-46a4-9027-29ddee056a8c" width="640" alt="워치 앱 빌드 성공">

**② 워치 시뮬레이터 켜기**

설치된 워치 시뮬레이터 목록에서 하나를 골라 켭니다. 괄호 안의 긴 문자열이 기기 ID(UDID)입니다.

```bash
xcrun simctl list devices available | grep -A6 -- "-- watchOS"
xcrun simctl boot "<워치 UDID>"
open -a Simulator
```

<img src="https://github.com/user-attachments/assets/78c07d6c-bacd-4f0f-8879-2e6e8c90e72d" width="640" alt="워치 시뮬레이터 목록">

**③ 워치 앱 설치와 실행**

```bash
xcrun simctl install booted "build/Build/Products/Debug-watchsimulator/diving_v3 watch Watch App.app"
xcrun simctl launch booted duckgii.diving-v3.watchkitapp
```

설치는 아무 메시지 없이 끝나고, 실행하면 `duckgii.diving-v3.watchkitapp: <프로세스 번호>`가 나옵니다.

<img src="https://github.com/user-attachments/assets/f6d1ffc8-22f5-4343-b29a-3ab474b2b212" width="640" alt="워치 앱 설치와 실행">

시뮬레이터 창에 다이빙 화면이 뜹니다.

<img src="https://github.com/user-attachments/assets/65d616ab-d612-4f60-8e57-e32a92730038" width="640" alt="Simulator 창에 뜬 워치 앱">

워치 화면만 캡처한 모습입니다(`xcrun simctl io booted screenshot 파일이름.png`). 상단 이미지, 가운데 배지 3개, 아래 `Dive Time`, `Depth` 캡슐이 보입니다.

<img src="https://github.com/user-attachments/assets/c37b523b-3426-4f62-ad1e-a4f2e0c974f0" width="240" alt="워치 앱 실행 화면">

> 캡처에 쓴 Apple Watch SE (40mm)처럼 작은 화면에서는 가운데 배지의 숫자(`52m`, `5:00`, `25°C`)가 `5...`처럼 잘려 보입니다. 레이아웃을 더 다듬어야 하는 부분입니다.

**④ iOS 앱 빌드, 설치, 실행**

```bash
xcodebuild -project diving_v3.xcodeproj -scheme diving_v3 \
  -destination "generic/platform=iOS Simulator" \
  -derivedDataPath build CODE_SIGNING_ALLOWED=NO build

xcrun simctl boot "<iPhone UDID>"
xcrun simctl install "<iPhone UDID>" build/Build/Products/Debug-iphonesimulator/diving_v3.app
xcrun simctl launch "<iPhone UDID>" duckgii.diving-v3
```

<img src="https://github.com/user-attachments/assets/841a10c6-50d3-4c2c-9b06-bd9623b54ac2" width="640" alt="iOS 앱 빌드 성공">

<img src="https://github.com/user-attachments/assets/1f57595b-44d4-4a97-b2c7-ee446bbb09f7" width="640" alt="iOS 앱 설치와 실행">

iOS 앱은 아직 기본 템플릿이라 실행하면 빈 흰 화면이 뜹니다. 정상입니다.

<img src="https://github.com/user-attachments/assets/3a3f7b03-f6ed-4795-8e2f-068030dab1a9" width="240" alt="iOS 앱 실행 화면 (빈 화면)">

### 정리

```bash
xcrun simctl shutdown all   # 켜 둔 시뮬레이터 끄기
rm -rf build                # 터미널 빌드 결과물 지우기
```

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
