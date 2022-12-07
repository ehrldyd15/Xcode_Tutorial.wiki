# OBJC 프로젝트에서 Swift코드 사용하기

## 1. Project -> Build Settings -> Defines Module(Search) -> Yes로 변경

<img width="1453" alt="스크린샷 2022-12-07 오전 9 58 35" src="https://user-images.githubusercontent.com/46097621/206062119-99d0780f-a897-4530-b540-442d8bf77e4c.png">

## 2. Project -> Build Settings -> Product Module Name(Search) -> 프로젝트명 기본 세팅이 되어있다. 

<img width="1230" alt="스크린샷 2022-12-07 오전 9 59 18" src="https://user-images.githubusercontent.com/46097621/206062142-5987a50e-bfbb-4094-a816-1d9921098b48.png">

Product Module Name 항목은 기본적으로 프로젝트 이름 뒤에 특수 아이디가 붙는 형태로 기본적으로 설정되어 있는데 

이러면 제대로 못 찾기 때문에 그냥 프로젝트 이름을 또박또박 적어주자

## 3. Swift 파일을 생성해 준다.

<img width="1308" alt="스크린샷 2022-12-07 오전 10 09 12" src="https://user-images.githubusercontent.com/46097621/206062967-5c23d743-faee-431e-a7d0-da9a1dea9c0a.png">

Bridge Header를 추가하는 알림이 뜨면 추가하도록 하자

## 4. 생성된 Swift 파일에 함수를 작성한다.

<img width="1077" alt="스크린샷 2022-12-07 오전 10 16 24" src="https://user-images.githubusercontent.com/46097621/206063995-fdb4024e-8986-41f4-8683-9db5eba7b265.png">

NSObject는 Objective-C의 최상위 클래스이기 때문에 상속을 받아둔다.

@objc의 역활은 Objective-C 측에서 Swift 코드의 심볼을 파악 할 수 있게 해 주는 용도이다. 

스위프트의 심볼은 영문자 외에도 유니코드 대부분의 문자를 쓸 수 있다. 

하지만 이런 유니코드는 Objective-C 측에서 인식하지 못 하는 심볼이다. 

그래서 @objc 커맨드를 통해 Objective-C 쪽에서 이해가 가능한 이름을 붙여줄 수 있다.

## 5. OBJC 파일에서 Swift 함수를 호출해보자.

<img width="1077" alt="스크린샷 2022-12-07 오전 10 17 25" src="https://user-images.githubusercontent.com/46097621/206064010-4751945d-0525-4715-ae06-27ed898823ed.png">

우선 #import "OBJC_Project-Swift.h"를 해주는데

이미 생성된 Swift 파일의 클래스 이름을 import하는게 아니라 OBJC 프로젝트의 이름 자체를 import한다.

그리고 Swift의 함수를 호출해보면 로그가 찍히는 것을 확인할 수 있다. 

### 자료 출처 

http://seorenn.blogspot.com/2014/08/objective-c-swift.html
