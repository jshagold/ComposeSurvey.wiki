Welcome to the ComposeSurvey wiki!

개발 일지

[프로젝트 개발 전 예상 단계]
1. 요구사항 정리, 설문 JSON 구조 설계, 데이터 모델 정의
2. 레이어 구성 - Datasource, Repository, View
3. 질문 타입별 Composable UI 개발 - Text, Radio, CheckBox, Slider, Likert Scale
4. 에러 처리 - (작업하며 진행 중)
5. ViewModel 구현 - State 관리
6. 설문 화면 구현 - SurveyList, SurveyCheck (+ State, Navigation) 관리
7. 결과 요약 화면 구현 - 
8. 프로젝트 1차정리 - 전체 리팩토링, 코드 정리, Readme 정리
9. (추가) Flow 적용 / 설문결과 저장, 내보내기 / 테스트 작성 / MVI 구조로 전환 / UI 꾸미기

[진행해온 프로젝트 개발 단계]
* 04/17 - 레이어 별 Model 변경





[회고]
* 'as' 캐스팅은 가급적 사용하지 말자. Kotlin의 when smart-cast나 if(is ...)방식으로 분기해서 사용하자. 분리된 타입을 component에 넘기는 패턴을 사용!