# OBJC AppDelegate에서 Swift AppDelegate 사용하기

![스크린샷 2022-12-27 오전 11 48 23](https://user-images.githubusercontent.com/46097621/209603466-1c978190-1c73-4096-8e68-ae3536bc0f3f.png)

편의상 싱글톤으로 작성하며 스위프트 AppDelegate에서 함수명은 application을 제거한 후 일반 함수처럼 작성한다.

또한, application을 포함한 기타 변수들은 그대로 작성한다.

@objc 키워드는 필수이다.

![스크린샷 2022-12-27 오전 11 48 10](https://user-images.githubusercontent.com/46097621/209603468-f7d1ae19-f5a9-44ac-ba6c-cca915b4abb2.png)

앞서 스위스트 AppDelegate 함수에서 application를 OBJC에서는 가로열고 호출할 수 없어서 

함수명 뒤에 With + Applecation을 붙여준다

didFinishLaunchingWithOptions + With + Application = didFinishLaunchingWithOptionsWithApplication