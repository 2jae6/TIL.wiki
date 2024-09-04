## 배경

iOS 18, Xcode16 과 Swift6 가 곧 정식 릴리즈 될 시점이 다가왔습니다.
iOS18 베타버전이 나온지도 됐고 서비스에 문제가 없는지 확인이 필요하였습니다.

iOS 18 올린 뒤 발열이나 기기 자체의 이슈들은 레딧 등에 많이 올라왔으나 앱 서비스 자체에 문제되는 이슈들은 많이 찾아보기 어려워서 자체 사내 앱 테스트를 진행하였습니다.

테스트를 진행한 결과 큰 이슈는 없었으나 다음과 같은 이슈들을 만날 수 있었습니다.


### Xcode16 16.1.0 Beta + Swift6
1. 프로젝트 빌드 시 SDK 와 UIKit 스켈레톤 부분에서 MainActor, Cuncurrency 컴파일 오류가 발생하였습니다.


### 앱 서비스 이슈

1. 네비게이션을 교체하는 방식의 화면에서 탭바가 날아가는 현상이 있었습니다. 
2. SwiftUI 로 구현된 BottomSheet (Self-Sizing 이 적용된) 에서 iOS 18 이상 기기에서만 present 시 화면 흔들림이 있었습니다. 


### 해결


SwiftUI onFrameChaged 를 사용하여 바텀시트를 구현하는 컴포넌트에서는 Xcode16 부터 사용 가능한 OnGeometryChange 를 이용하여 해결하였습니다. 

https://developer.apple.com/documentation/swiftui/view/ongeometrychange(for:of:action:)-6tl7p 




