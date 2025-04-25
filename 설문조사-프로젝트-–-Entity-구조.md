## 📦 Entity 관계도

```
┌────────────────────┐          ┌────────────────────────┐          ┌──────────────────────┐
│   SurveyEntity     │ 1      N │   QuestionEntity       │ 1      N │    AnswerEntity      │
├────────────────────┤          ├────────────────────────┤          ├──────────────────────┤
│ id (PK)            │◄───────▶│ id (PK)                │◄───────▶│ id (PK)              │
│ title              │          │ surveyId (FK)          │          │ surveyId (FK)        │
│ description        │          │ questionText           │          │ questionId (FK)      │
│ createdAt          │          │ type                   │          │ answerGroupId        │
└────────────────────┘          │ jsonOption             │          │ answerValue          │
                                └────────────────────────┘          │ answeredAt           │
                                                                    └──────────────────────┘
```

---

## 🟦 SurveyEntity

| 필드명       | 타입     | 설명                         |
|--------------|----------|------------------------------|
| `id`         | `Long`   | Room PK (autoGenerate)       |
| `title`      | `String` | 설문 제목                    |
| `description`| `String?`| 설문 설명                    |
| `createdAt`  | `Long`   | 생성 시각 (timestamp)        |

---

## 🟨 QuestionEntity

| 필드명         | 타입       | 설명                                            |
|----------------|------------|-------------------------------------------------|
| `id`           | `Long`     | Room PK                                        |
| `surveyId`     | `Long`     | 설문과 연결되는 외래키 (SurveyEntity 참조)     |
| `questionText` | `String`   | 질문 내용                                      |
| `type`         | `String`   | 질문 타입 (e.g., single_choice, likert 등)    |
| `jsonOption`   | `String?`  | 선택지 목록을 담은 JSON 문자열 (nullable)      |

---

## 🟩 AnswerEntity

| 필드명          | 타입     | 설명                                                  |
|-----------------|----------|--------------------------------------------------------|
| `id`            | `Long`   | Room PK                                               |
| `surveyId`      | `Long`   | 설문 ID (조회 최적화를 위해 중복 저장)               |
| `questionId`    | `Long`   | 질문 ID                                               |
| `answerGroupId` | `String` | Survey기준으로 사용자의 응답을 묶는 식별자 (UUID 등)    |
| `answerValue`   | `String` | 사용자의 응답 값                                     |
| `answeredAt`    | `Long`   | 응답 시각 (timestamp)                                |

---
