# PR Review 2024

## 배경
- 팀 내 PR 리뷰 문화 개선에 대한 높은 관심
- Works -> Slack

## 개선방향
- [우아한형제들 코드리뷰 문화 개선](https://techblog.woowahan.com/7152/)
- 리뷰와 머지 시점
    - 개발(D-5)
    - QA(D-0)
    - 자동화(?)

- 슬랙 메세지를 통한 Notify
    - PR의 적절한 머지시점으로부터 얼마나 남았을까 - PR 이름 변경 자동화
    - head -> base 정보
    - PR이 올라온 시점과 새 업데이트 시점

- 보다 개선된 PR 템플릿 및 코멘트
    - Before & After

      <img width="676" alt="스크린샷 2023-12-19 오전 5 27 15" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/4897684c-9425-4c55-b857-1e47ffa61e69">

    - Pn rule

      <img width="343" alt="스크린샷 2023-12-19 오전 5 25 09" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/6b845c8f-f644-4fdb-b152-612266f8c6d7">

## Webhook & Github Action

### Webhook
- End-Point에서 발생한 Event가 App으로 수신되는 형태
- Reverse API, Web Callback, HTTP PUSH API

  <img width="400" alt="스크린샷 2023-12-19 오전 5 41 49" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/1dd17cbc-4107-435f-9a52-476538d0a943">

- polling과 다르게 App에서 지속적으로 요청을 하지 않아도됨
- 웹훅 서비스 URL을 등록하면 End-Point Event 발생시 해당 URL로 발생에 따른 데이터를 App으로 전달해줌
- 알림봇 등에 적합함

### Github Action




## 적용
- [slack app directory](https://community-cic.slack.com/apps)

  <img width="1466" alt="스크린샷 2023-12-19 오전 5 32 16" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/8175febc-e617-479a-bcf1-4cde93fa7628">

    - 연결

