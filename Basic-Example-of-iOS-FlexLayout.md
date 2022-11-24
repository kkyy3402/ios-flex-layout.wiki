
### Installation (with Cocoapods)
iOS 프로젝트 root에서 Podfile에 다음 내용을 추가한 후, pod install 명령어를 입력한다. 
> pod 'FlexLayout'

### FlexLayout의 주요 장점 
1. UIStackView와 비슷한 역할을 수행하며, 8배 정도의 빠른 속도를 보장해준다.
2. css의 Flexbox와 동일한 구조를 가져 이해하기 수월하고, 수정이 용이하다. 

### FlexLayout 요구사항
- iOS 8.0+ (2022/11/24 기준, 대부분의 iOS Device를 커버한다고 보아도 무방)
- Xcode 8.0+ / Xcode 9.0+ (언제시절 버전이니..?)
- Swift 3.0+ / Swift 4.0 

### FlexLayout? PinLayout
PinLayout은 절대좌표 지정방식, FlexLayout은 Row/Column의 조합으로 이루어진 View를 커버하기에 좋다고 함. 
대부분의 UI는 Row/Column의 조합으로 이루어지기에 대부분 커버되지만, 절대좌표를 활용한 디테일한 UI 구현을 해야하는 경우 PinLayout으로 커버해야하는 경우가 있다고 한다.

### FlexLayout의 기본적인 사용 방법
1. UI Component들이 add되는 Container를 define한다.
2. 

### 1. Setup Container 

```swift

import FlexLayout

let rootFlexContainer: UIView = UIView()

init() {
  self.view.addSubView(self.rootFlexContainer)
  self.rootFlexContainer.flex.define { flex in
  
  }
}

```

### column로 구성되는 container 예제
> self.rootFlexContainer.flex.direction(.column).define { }

### row로 구성되는 container 예제
> self.rootFlexContainer.flex.direction(.row).define { }



출처 
1. https://green1229.tistory.com/242
2. https://zeddios.tistory.com/1251
