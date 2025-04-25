## 📦 Entity 관계도

```
┌────────────────────┐          ┌────────────────────────┐          ┌──────────────────────┐
│   SurveyEntity     │ 1      N │   QuestionEntity        │ 1      N │    AnswerEntity       │
├────────────────────┤          ├────────────────────────┤          ├──────────────────────┤
│ id (PK)            │◄────────▶│ id (PK)                │◄────────▶│ id (PK)              │
│ title              │          │ surveyId (FK)          │          │ surveyId (FK)        │
│ createdAt          │          │ questionText           │          │ questionId (FK)      │
└────────────────────┘          │ type                   │          │ answerGroupId        │
                                │ jsonOption             │          │ answerValue          │
                                └────────────────────────┘          │ answeredAt           │
                                                                   └──────────────────────┘
```