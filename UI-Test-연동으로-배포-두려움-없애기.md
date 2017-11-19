### 효율적으로 게으르고, Scale Up 해야한다. :) 
## intro
### PRODUCT DEVELOPMENT : 새로운 기능 개발, 버그수정
### UNIT TEST : 최소단위 테스팅, 코어 모듈 점검
- CONTEXT 분리 : 모듈마다, 객체마다 분리 
- 스파게티 코드 제거
- 뿌러지지 않은 코드? Fragile..
- Fase and Fragile  : 하면 내 코드를 확인해봐야한다. 
- 시나리오
1) 화면 노출시 API 호출 이후 화면에 내용 랜더링 (mvp 패턴으로 개발)
 - 에러시 토스트로 알림.
 - View역할? view에는 if문이 없는 코드문 
 - Presenter의 역할? 어떻게 보여줘야하는지 로직 추가됨. 
2) Unit Test
 - Arrange : Given vaild post URL is Returned
 - Act : When View is Attached
 - Should Correctly Render with Valid Data..
<code> verify(mView, aTListOnce()); </code>
3) Circle CI 연동
 - Circle.Yml생성
  : Basic Directory 공식 문서에 제공되는 스크립트에서 조금 수정..  테스트가 60s가 이상되면 문제이기 때문에 slack noti

### MOCK UI TESTING : 필수 기능 점검
1) Espresso google 공식 지원
2) 무작정 UI 테스트 설계시
  - UI 테스트 수백개
  - 외부환경에 영향을 받는 것을 최소화 할 수 있는 것 : 네트워크 환경 불안정, 기능 변경 등
  - 유지보수 포인트 추가 
3) Dagger2를 통한 의존성 주입
  - 안정성 테스트를 위해 UI 테스트시 가짜 객체 주입
  - 상용 코드에 최대한 영향을 주지 않게.. 상용코드에 IF문이 들어가있음.. 

4) Activity Test Rule : Activity를 통해 원하는 시점에서 콜백 .. 
5) 환경에 맞는 Mock Dependencies 주입..
6) Espresso 를 이용해서 테스트 케이스 작성..
7) Firebase Test Lab : 원격 환경에서 테스트 
 - 로컬환경에서 남는 노트북으로 세팅가능
 - 안정적 테스팅 환경을 위해 Test Lab 이용
 - 로그, 영상, cpu 및 메모리 성능 확인 가능..
 - UI 테스트를 하면서 나온 화면, 로그, 영상 등이 통계로 나온다.  
 - 설계순서 
   - CI 환경에서 AndroidTest APK 빌드 
   - 저장해둔 Gcloud 서비스 키를 이용해서 firebase에 업로드..
   - 결과값을 받아서 개발자들에게 노티...

8) 성능테스트 
 - 스크롤시 평균 fps : 스크롤시 fps 값 계산,, 24fps -> Fluid Motion, 30~60fps 차이 못느낌
 - cold start time : 앱이 커질수록 초기 세팅 방대해져 느려질 수 있다, reportFullyDrawn() 메소드를 통해 접근 가능 : 시간이 얼마나 걸리면서 ui가 그려지나.. 
 - mock ui testing과 동시에 진행. 
 - Tiny Dancer 연동 : frame 테스트 로그 남김
 
### PERFORMANCE TESTING : 성능 저하 확인 및 방지
### RELEASE : 안전하게 배포

## SUMMARY
### 개선된 프로세스를 통해 품질 향상이 가능하다. 
### github.com/wotomas/newyorktimesmvp
### 배포 프로세스 공유 및 개선
### 안드로이드 테스팅 설계 및 시행착오
### 앞으로의 개발 방향 
