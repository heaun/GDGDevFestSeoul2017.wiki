
## FORM AND CONTROL
### ACTUAL / FORM (ACTIVITY, FRAGMENT) / TARGET / VARIANCE
###DATA BINDING
= 폼(SCREEN STATE) <-> 도메인 객체(SESSION STATE) 동기화 하는과정
= 동기화 과정이 양방향, 단방향 관계가 있다. 
?) 양방향 ㅠBINDING 참조를 쓰지 않은 이유는 "순환참조" 문제 였다. 한가지 해법은 타임 스탬프로 변경 시점을 비교..
 BUT, 타임스탬프 비교때문에 추가적인 비교 필요 -> 대량의 상태를 다루기 어렵다. 추가적 용량 필요, 성능상의 문제 있다. 
그래서 ANGULAR 2, REACT 부터는 양방향 BINDING을 하지 않을 예정이라고 함. 

## MVC
### Separated Presentation + Observer 
GUI
CLI
DOMAIN :  재사용 가능한 부분, MODEL의 객체 
-----------------------------------------
Controller : 입력을 받아 무엇을 할지 결정 
View
Model 플랫폼(UI)에 대한 지식 없음

초기 MVC는 Observer에 완전 의존했었음.  주요 제어 흐름이 Model. 
### MVVM
- Model - view - view model
- view -> viewmodel -> model 
- view -> pm(presentation model) -> model 

### MVC : Passive Model
- Controller -> Model -> View
: Controller가 더 많은 책임을 가지는 방식. 
View 역할은 한정적이나 View, Model을 구독할 수 없을 때 효과적, 
http 기반의 웹 프로그래밍
View로직을 넣기 힘든 과정*XML 로 ui가 생성되는 안드로이드 등..
Activity, Fragment를 Controller로 잡고 XML으로 생성된 뷰 객체들은 Controller에서 전달하는 것이 좋다. 

### MVP
- Model-> View -> Presenter
:Form과 Controls과 mvp를 합치려는 ibm의 노력.. 
View가 model을 다루는 방식에 두가지 스타일이 있다. 
1) supervising controller -view가 model에서 옵저버 패ㅌㄴ을 통해 가져간다.
2) passive view - presenter가 view의 갱신을 책임진다. 

안드로이드는 주로 activity와 그 부속 view 객체들을 통채로 mvp의 viewㄹ 잡으며 이벤트 등을 등록된 presenter에게 바로 전달하는 시으로 구성. 
인터페이스를 상속받는 등의 구서은 mvp의 본질을 아니다. 단순하게 깔끔한 것 뿐..

** pm vs mvvm : mvvm은 pm의 특별한 형태일뿐.. 

** 단방향

### FLUX패턴
ACTION -> DISPATCHER -> STORE - VIEW
               |_______ACTION___|
DISPATCHER : 어디서 호출할지 결정됨. (eventbus)
STORE : SOTRE의 값이 VIEW에게 전달하여 화면을 구성 (핸들러)
Rxjava (함수형), 반응형, eventbus
