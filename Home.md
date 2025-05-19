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

우선 기본 구현하고자 했던 기본 '동작'에 대한 구현은 끝났다.  
지금까지 진행했던 내용을 한번 정리하고 2차 개발에 들어가려고 한다.

---

### 🔹 기능 명세
- JSON 파일로 정의된 설문지를 가져와서 DB에 저장
- DB에 저장되어있는 설문지 리스트 보여주기
- 설문지 질문들을 화면에 그려주고 설문할 수 있어야함
- 설문지 질문들의 답변을 DB에 저장
- 설문지 별 답변 통계 화면 보여주기

---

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

---

### 🔹 구현 내용

#### 🔸 app

##### ✅ 모듈 구조
```
📦 app/
├── app
├── error
├── mapper
├── model
├── view/
│   ├── components
│   │   ├── chart
│   │   ├── dialog
│   │   └── extension
│   ├── navigation
│   ├── state
│   └── theme
└── viewmodel
```
##### ✅ 구현 설명
- app: Application 클래스
- error: UI 레이어에서 사용할 error 관련 코드
- mapper: Domain Model을 UI 레이어 Model로 변환하는 Mapper
- model: UI 레이어에서만 사용하는 Model
- view: UI와 관련된 패키지 (navigation, screen, state, theme, components)
- viewmodel: viewmodel 관련 패키지


#### 🔸 core

##### ✅ 모듈 구조
```
📦 core/
├── constants
├── exception
├── result
└── serialize
```
##### ✅ 구현 설명
**core 모듈은 최소한의 범위로 유지하며, 불필요한 의존성 확장을 방지해야만 한다**
- constants: 상수 관련 패키지
- exception: 예외 관련 패키지
- result: Result 패턴의 공통 반환 타입
- serialize: 직렬화 관련 패키지