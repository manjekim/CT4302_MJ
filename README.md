# CT4302_Chatbot

Dialogflow(다이얼로그플로우) 챗봇의 **fulfillment 웹훅** 서버입니다.
Node.js와 Express로 구현되어 있으며, 사용자의 발화에서 추출된 파라미터를
받아 `info.json`에 정의된 답변을 돌려줍니다.

## 요구 사항

- [Node.js](https://nodejs.org/) (npm 포함)

## 설치

```bash
npm install
```

## 실행

```bash
npm start
```

기본 포트는 `5000`이며, 환경 변수 `PORT`로 변경할 수 있습니다.

```bash
PORT=8080 npm start
```

서버가 뜨면 콘솔에 `Server listening`이 출력됩니다.

## 동작 방식

Dialogflow가 보내는 `POST /` 요청의 본문(`queryResult`)에서 세 가지
파라미터를 읽어 답변을 구성합니다.

| 파라미터 | 의미 |
| --- | --- |
| `what` | 질문 대상(예: `밥`) |
| `who`  | 주체(예: `강아지`) |
| `when` | 시점(예: `아침`) |

`action`이 `what.who.when`이면 `info.json[what][who][when]` 값을
`fulfillmentText`로 응답하고, 그 외에는 기본값 `'0'`을 응답합니다.

### 요청 예시

```json
{
  "queryResult": {
    "action": "what.who.when",
    "parameters": {
      "what": "밥",
      "who": "강아지",
      "when": "아침"
    }
  }
}
```

### 응답 예시

```json
{
  "fulfillmentText": "1"
}
```

## 데이터: `info.json`

답변 데이터는 `what` → `who` → `when` 순서로 중첩된 JSON입니다.

```json
{
  "밥": {
    "강아지": {
      "아침": "1",
      "점심": "2"
    }
  }
}
```

새 답변을 추가하려면 같은 구조로 키와 값을 넣으면 됩니다.
