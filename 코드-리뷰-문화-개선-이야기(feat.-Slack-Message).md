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
- 빌드 테스트 등을 자동화할 수 있는 GitHub에서 제공하는 CI/CD 플랫폼
- 레포지토리에서 쉽게 CI/CD 결과를 확인하고 관리할 수 있음
- YAML 포맷을 사용하여 가독성이 높음
- 구현되어 있는 액션들을 활용해 CI/CD 플로우 작성 가능

```yml
name: hellojaeyoon action
on:
  push:
    branches:
      - main
      - 'releases/**'
  pull_request:
    branches:    
      - main
      - 'releases/**'
    branches-ignore:    
      - 'mona/octocat'
      - 'releases/**-alpha'
jobs:
  build:
    name: hello

    runs-on: ubuntu-latest
    steps:
      - name: Hello world
        #사용할 action, 브랜치
        uses: actions/hello-world-javascript-action@v1
        with:
          who-to-greet: 'hellojaeyoon'
        id: hellojaeyoon

      - name: Echo the greeting's time
        run: echo 'The time was ${{ steps.hello.outputs.time }}.'
```


```yml
# workflow의 이름
name: hellojaeyoon action
```
<img width="788" alt="스크린샷 2023-12-19 오전 6 03 51" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/5b9d05e7-fd3b-4444-807e-2d11305cb096">

```yml
# workflow를 트리거 하는 이벤트들 등록
on:
  push:
    branches:
      - main
      - 'releases/**'
  pull_request:
    branches:    
      - main
      - 'releases/**'
    branches-ignore:    
      - 'mona/octocat'
      - 'releases/**-alpha'
```

- [트리거 목록](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)
- POSIX TIME
<img width="329" alt="스크린샷 2023-12-19 오전 6 09 13" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/3825d7d6-633c-475a-b51a-ce617b0476eb">

```yml
# POSIX unix time을 이용한 스케쥴링
on:
  schedule:
    - cron: '30 5 * * 1,3'
    - cron: '30 5 * * 2,4'

jobs:
  test_schedule:
    runs-on: ubuntu-latest
    steps:
      - name: Not on Monday or Wednesday
        if: github.event.schedule != '30 5 * * 1,3'
        run: echo "This step will be skipped on Monday and Wednesday"
      - name: Every time
        run: echo "This step will always run"
```


```yml
# job들은 병렬적으로 수행됨
# 만약 job1, job2, job3에 순서가 필요하다면
# job 내에 needs 필드를 통해 아래와 같이 작성
jobs:
  job1:
  job2:
    needs: job1
  job3:
    needs: [job1, job2]

jobs:
  build:
    name: first-job
    # 필수필드! job이 실행될 머신의 타입 - 가상환경 or [self-hosted]
    # 카페의 경우엔 [self-hosted]으로 CI에서 실행
    runs-on: ubuntu-latest
    steps:
      - name: Hello world
        uses: actions/hello-world-javascript-action@v1
        # 실행시 필요한 값 input
        with:
          who-to-greet: 'hellojaeyoon'

      - name: Echo the greeting's time
        run: echo 'The time was ${{ steps.hello.outputs.time }}.'
```
<img width="777" alt="스크린샷 2023-12-19 오전 6 16 11" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/3a4f2e9d-f262-4bb8-a9ca-c2400436e868">


## 적용
1. [slack app directory](https://community-cic.slack.com/apps)

  <img width="1466" alt="스크린샷 2023-12-19 오전 5 32 16" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/8175febc-e617-479a-bcf1-4cde93fa7628">

    - 채널 Webhook URL: https://hooks.slack.com/services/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

2. 레포 세팅 > 시크릿 > 웹후크 URL 등록

<img width="1270" alt="스크린샷 2023-12-19 오전 6 41 30" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/40cf2ede-c4d2-459b-93a4-cbba70af758e">

- GitHub Action

1. Workflow 생성
<img width="673" alt="스크린샷 2023-12-19 오전 6 31 04" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/aff57855-ae31-4a49-931c-a73c663bb9c2">

2. npm init 및 필요한 패키지 install
```terminal
$ npm init
$ npm install @actions/core
$ npm install @actions/github
```

3. github이 읽어줄 action.yml 파일 생성
- GitHub Actions는 아래와 같은 명세서를 action.yml 파일로서 정의함
  - action이 어떠한 환경에서 실행되는지
  - action을 사용하려면 어떤 인자를 전달해 줘야 하는지

```yml
name: "TEST"
description: "TESTDescription"
author: "hello"
inputs:
  GIT_TOKEN:
    description: GitHub token used to make API requests
    required: true
  pr_title:
    description: pr_title token used to send to Slack
    required: false
  WEBHOOK_URL:
    description: Webhookurl
    required: true
  GITHUB_CONTEXT:
    description: GITHUB_CONTEXT
    required: true
  OPEN_ISSUES_COUNT:
    description: OPEN_ISSUES_COUNT
    required: true
  GITHUB_PR_URL:
    description: GITHUB_PR_URL
    required: false
runs:
  using: "node16"
  main: "./index.js"
```

4. 실행할 index.js 파일 생성 및 작성
```javascript
const core = require('@actions/core');
const github = require('@actions/github');
const { IncomingWebhook } = require('@slack/webhook');

const url = core.getInput('WEBHOOK_URL');
const webhook = new IncomingWebhook(url);

...

class PullRequest {
  constructor(name, url, head, base, created_at, updated_at) {
    this.name = name;
    this.url = url;
    this.head = head;
    this.base = base;
    this.created_at = created_at;
    this.updated_at = updated_at;
  }
}

var attachments = [];

// Send the notification
(async () => {

	try {
		const token = core.getInput('GIT_TOKEN');
		core.setOutput('token', token);
		const octokit = github.getOctokit(token);
		global.octokit = octokit;
		...
                fetchAllPages
		    const { data } = await request({ ...params, per_page: 100, page });
		    for (var i = 0; i < data.length; i++) {
			  var object = data[i];
			  const pullRequest = new PullRequest(object.title, object.html_url, object.head.label, object.base.label, object.created_at, object.updated_at); 
			  result.push(pullRequest);
		    }
		...

		const listOfPRs = await fetchAllPages(global.octokit.rest.pulls.list, {
		    owner: github.context.repo.owner,
		    repo: github.context.repo.repo,
		    state: "open",
		  });

		...

		for (var i = 0; i < listOfPRs.length; i++) {
		    ...
		    const headToBaseContext = `${pr.head}` + " -> " + `${pr.base}`;
			const timewhenCreate = time_ago(new Date(pr.created_at));
			const timewhenUpdate = time_ago(new Date(pr.updated_at));
		    ...
		    const slackMessage = {
			  ...
		    };
		    attachments.push(slackMessage);
		    ...
		}
		...
	  	await webhook.send({
	    	text: `${open_issues_count}개의 PR이 여러분들의 관심을 기다리고 있어요~`,
	        attachments: attachments
	 	});
	} catch (error) {
		core.setFailed(error.message);
	}
	
})();
```
<img width="604" alt="스크린샷 2023-12-19 오전 6 51 44" src="https://github.com/hellojaeyoon/slackBotJavaScript/assets/68373518/c22d231c-7607-40d7-b4d1-feb5910f9634">

## ing..
- 카페 레포 적용
- 슬랙봇 메세지에 대한 추가 customize(논의)
- js 파일의 구조화

