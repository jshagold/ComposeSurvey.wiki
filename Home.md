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



### 🔹 모듈 별 개발 고민

---

#### 🔸 core

##### ✅ core 모듈 도입 배경

프로젝트 전체적으로 의존성을 낮추는 것을 목표로 하고 개발하고 있는 상황에서 Exception이나 Constants들을 추가하게 되면서 고민이 들었다.

> "공통 함수나 코드들을 `core` 모듈에 두는 것이 개발, 관리에 좋아 보이는데, 그렇게 할 때 발생하는 **모듈 간 의존성 증가**가 괜찮은 걸까?"    

> "중복 코드를 감수하더라도 **의존성을 줄이는 방향이 더 좋은걸까?**"

core 모듈이 없다고 하면 exception이나 공통 constants들이 각 모듈들에 중복해서 들어가게 되고 각각 mapping을 따로 해야 하는 과정이 필요하게 되고,  
공통(core) 모듈을 만들게 되면 모듈 간 의존성이 높아지는 상충되는 상황에서 고민이 되었다.

고민 후에 중복 코드와 모듈 간의 mapping 과정에서 발생할 수 있는 오류와 작업에 드는 시간, 비용이 의존성 증가에 비해서 손해라고 생각해서 `core` 모듈을 개발하기로 결정했으나,  
`core` 모듈은 **제한을 강하게 둬서 남용하지 않도록** 정했다.  
상수(`Constants`), 예외(`Exception`), `Result`(Result 패턴), `Serialize` 만 사용하기로 하고,  
여기서 추가로 필요해지게 된다면 `core` 모듈을 `core-common`, `core-android` 같이 모듈을 상세히 나누는 방식으로 구현하기로 결정했다.

##### ✅ 결론 및 방향성

- **중복 코드와 mapping 과정에서 발생할 수 있는 오류 등의 개발, 유지보수 비용이 더 크다고 판단**했다.
- 공통 모듈(core)을 사용하되 **남용을 방지하기 위해 사용 범위를 명확히 제한**하기로 했다.

**사용 가능한 항목:**
- 상수 `Constants`
- 예외 `Exception`
- 공통 반환 타입 `Result` (Result 패턴)
- `Serialize` 관련 코드

**추가로 필요할 경우:**
- `core-common`, `core-android` 등으로 core 모듈을 세부적으로 나눠서 사용

> ⚠️ `core` 모듈은 **최소한의 범위로 유지**하며, 불필요한 의존성 확장을 방지할 것

---

#### 🔸 domain

##### ✅ 현재 domain 모듈 구성

```
📦 domain/
├── model
├── repository
└── usecase(empty)
```

##### ✅ UseCase 구현에 대한 고민

UseCase를 정말 **원칙(단일 책임 원칙)**에 맞게 클래스를 하나씩 따로 구현해야 하는지,  
아니면 **비슷한 기능들을 통합한 클래스로 구현**해야 할지에 대한 고민이 있었다.

`operator fun invoke()`를 사용하면 객체를 함수처럼 사용할 수 있고,  
UseCase를 구현하기에 좋아 보여서 사용하려고 보니까 생긴 고민으로,

예를 들면 `get/set` 용도로 UseCase를 분리해서  
`GetFontSizeUseCase`, `SetFontSizeUseCase`로 구성하고 호출하려고 보니,  
너무 단순한 구성이라 오히려 클래스만 많아지고 **관리하기에 불편**해 보이게 되었다.  

그래서 `FontSizeUseCase`처럼 **비슷한 용도로 묶어서 구현**하자니,  
이번엔 또 **원칙에 위배**되는 것 같아 보여서 어떻게 구현해야 할지 고민이 되었다.

어떤 방향이 맞는지 결정을 내리지 못해서 지인들에게 물어봤을 때,  
**우선은 interface를 깔끔하게 나누고, 클래스 역할을 잘 나누는 것부터** 시작하라는 조언을 받았다.

조언을 듣고 보니 기능을 구현하기 위해 UseCase를 만드는 게 아니라  
**UseCase를 만들기 위해 기능을 나누는 느낌**이 들어서,  

**1차 개발에서는** repository의 interface와 클래스 역할을 먼저 잘 나누기로 했고,  
**2차 개발에서** 잘 나눈 interface와 class를 기반으로 UseCase를 구현하기로 결정했다. (지연)


