Welcome to the ComposeSurvey wiki!

# 개발 일지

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


## 🟥1차 개발 완료 후 정리

### 🔹 기능 명세
- JSON 파일로 정의된 설문지를 가져와서 DB에 저장
- DB에 저장되어있는 설문지 리스트 보여주기
- 설문지 질문들을 화면에 그려주고 설문할 수 있어야함
- 설문지 질문들의 답변을 DB에 저장
- 설문지 별 답변 통계 화면 보여주기

### 🔹 모듈 구조
```
📦 modules/
├── app
├── core
├── domain
├── data
└── database
```

| 모듈 | 역할 |
|------|------|
| **app** | UI 레이어 및 실제 앱 실행 모듈 |
| **domain** | 비즈니스 로직 레이어 모듈. `UseCase`, `Repository` 인터페이스와 비즈니스 로직 정의 |
| **data** | 외부 데이터 소스 (API, DB 등)에서 가져온 데이터를 가공/처리 하는 모듈. `domain`의 인터페이스 구현 포함 |
| **database** | Android Room 기반 DB 모듈. DAO, Entity, Database 포함 |
| **core** | 공통적으로 사용하는 constants, exception, result, serialize를 다루는 모듈 |

![image](https://github.com/user-attachments/assets/2323b6a8-a96f-4b21-9bd6-d55a1b973b57)



## 🟦회고
* 'as' 캐스팅은 다른 사용방법이 있다면 남발하지 말자. Kotlin의 when smart-cast나 if(is ...)방식으로 분기해서 사용하자. 분리된 타입을 component에 넘기는 패턴을 사용!

as 가 위험한 이유
| 문제                        | 설명                                                                 |
|---------------------------|----------------------------------------------------------------------|
| ❌ 런타임 예외 발생 가능        | 타입이 실제로 다르면 `ClassCastException`이 발생할 수 있음                 |
| ❌ 가독성 떨어짐               | 불필요하게 코드가 장황해지고 명확하지 않음                                 |
| ❌ Kotlin의 타입 안정성 무력화 | `smart-cast`는 컴파일 타임에 타입 체크가 가능하지만, `as`는 런타임에 판단됨 |