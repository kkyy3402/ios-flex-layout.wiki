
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
2. Container를 Layout한다. 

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
```swift
self.rootFlexContainer.flex.direction(.column).define { }
```

### row로 구성되는 container 예제
```swift
self.rootFlexContainer.flex.direction(.row).define { }
```

## container 꾸미기

### padding 주기
아래와 같이 간단하게 padding을 세팅할 수 있다. 
```swift
self.rootFlexContainer.flex.padding(12).define { }
self.rootFlexContainer.flex.paddingTop(12).define { }
self.rootFlexContainer.flex.paddingVertical(20).define { }
```

### grow(flex) 주기
아래와 같이 grow(flex)를 세팅할 수 있다. 
css와 마찬가지로 flex를 통해, 각 컴포넌트가 차지하는 비율이 변경된다.
```swift
self.rootFlexContainer.flex.define { (flex) in
            
    flex.addItem(self.label).grow(1)
    flex.addItem(self.label2).grow(1)
} 

self.rootFlexContainer.pin.all()
self.rootFlexContainer.flex.layout()
```

### layoutMode 
layoutMode는 child가 부모 container의 width, height 안에서 어떻게 동작하는지를 결정한다.
```swift
self.rootFlexContainer.flex.layout() = self.rootFlexContainer.flex.layout(mode: .fitContainer) //default
```

- fitContainer : 부모 view의 높이, 너비 둘다 사용
- adjustHeight : 부모 view의 높이만 사용
- adjustWidth : 부모 view의 너비만 사용

### 결론 
FlexLayout 라이브러리는 css의 flexLayout을 swift에서 거의 동일하게 사용이 가능하도록 도와주어, 
Swift에서 UI를 손쉽게 사용할 수 있는 라이브러리이다.

UIKit을 사용한 기존의 SnapKit보다 러닝커브 측면이나, 
코드의 간결성, 성능 측면에서 상당한 이점이 있는 것으로 보여 차기 프로젝트에서 적극적으로 도입해보고자 한다.

출처 
1. https://green1229.tistory.com/242
2. https://zeddios.tistory.com/1251
