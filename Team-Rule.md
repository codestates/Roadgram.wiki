# Team Rule

## Project-Schedule
|시간|내용|세부|
|:---:|:---:|:---:|
|09:00|Standup|출석체크, 전날 변동 사항과 오늘 목표 공유|
|09:30|Develop|개발|
|12:00|Lunch|점심 식사|
|13:00|Develop|개발|
|17:00|Code Review|코드리뷰 및 KPT 회고 작성|
|18:00|Dinner|저녁 식사|
|20:00~|Develop|개발|
* 주말은 10시에서 15시까지 작업 후 서로 연락을 금지한다. (유사 시 변경 가능)
* 의사결정 시 다수결을 우선으로 하고, 2:2로 나뉘었을 경우 해당 업무 담당자의 의견으로 결정한다.
* 회의 및 대화 시 쿠션어를 사용한다.
* 불가피한 사정으로 일정 불참 시 전날 12시까지 디스코드 채팅방에 공유한다.
* 힘들면 팀장 또는 팀원들과 공유한다.
* 매일 일정의 마무리로 Dev-log, 공유할 에러 핸들링 케이스 발생 시 Error handling card를 작성한다.
* Github Repository(로컬 제외) 관련해서 삭제나 수정을 해야할 경우, 화면 공유한 상태로 모든 팀원이 보면서 진행한다.
* 주어진 태스크를 책임감 있고 성실하게 수행한다.
  * '누군가는 하겠지.'라는 안일한 생각을 가지지 않는다.
  * 작업 중 모르는 부분이 생기면 검색을 통해 셀프 핸들링을 우선시하고, 그래도 해결이 어려울 경우 주저하지 않고 팀원들에게 도움을 요청한다.
  * 도움을 요청받은 팀원들은 문제를 해결하기 위해 최선을 다해 도와준다.
* 프로젝트 팀 운영에 있어 건의 사항은 자유롭고 적극적으로 제안하고 팀원들과 함께 규칙으로 지정한다.
* 진행하면서 개인적인 에러 사항이 있다면 팀원들과 공유해서 해결하고, 필요하다면 팀장에게 1:1 대화를 요청한다.


## Git Flow & Develop environment
### Commit Message
커밋 메시지로는 어떤 변경 사항이 있는지 맥락과 내용을 설명한다.
* 영문 50자 이내로 작성한다.
* 첫 글자를 대문자로 작성한다.
* 끝에 `.`는 생략한다.
* 대문자로 시작하며 동사 원형으로 작성한다.
* 무엇이 변경됐는지 쉽게 파악할 수 있게 작성한다.
* Example
```
Add get data API function
Fix API arguments
Update main page CSS
```

### Lint Rules
* Semi-standard를 따른다.

주요 규칙
* space는 두 칸, Tab은 사용하지 않는다.
* 오직 single quote만 사용, 템플릿 리터럴은 표현식 사용할 때만 사용한다.
* var는 사용하지 않는다.
* 키워드 다음엔 space 하나를 띄운다.

### Branch
|종류|사용 패턴|특징|
|:-:|:-:|:-:|
|main|main|배포 브랜치(production)|
|dev|dev|production 전 기본 개발 브랜치|
|feature|feature/issue No.-기능명|upstream dev에 병합(PR)|
|hotfix|hotfix/issue No.|main에 병합|

![](https://user-images.githubusercontent.com/61301574/131607944-412f6d1e-b851-4d0a-9e2b-2eff09bc9e5e.jpeg)

### PR
* 코드 컨벤션을 잘 지킨다. 컨벤션 오류로 인한 불필요한 코멘트는 시간 낭비이기 때문에 지양하는 것이 좋다.
* 리뷰 가이드라인을 잘 작성한다. 모든 코드 변경사항에는 의도가 필요하다. 의도치 않게 변경된 부분이 있다면 되돌려 놓아야 하고, 줄바꿈과 같이 아주 단순한 변경사항으로 리뷰어가 볼 필요가 없어도 코멘트를 달아 명시하여 리뷰 시간을 줄여준다. 또는, 사용된 라이브러리의 추가나 업데이트가 포함되었다면 Merge & Pull 후 설치 안내와 해당 라이브러리에 대한 간략한 설명을 기재한다.
* 작업 중 리뷰 가능 여부를 잘 명시한다. 아직 코드를 작성 중일 때에는 [WiP] (Work in Progress)를 타이틀 앞에 추가하고, 만약 작업이 끝났으면 이를 제거하고 review-needed 태그를 설정할 수 있다. 한 번 작업을 마쳤다고 끝난 것이 아니기 때문에 리뷰를 반영하는 중에도 이 과정을 반복하여 명시한다.
* PR 제목은 Commit Message 규칙과 동일하게 작성한다. 해당 PR의 작업들을 모두 포괄할 수 있게 작성한다. 

### Issue Card
* Issue 제목
```
[Issue Type] 내용(Dev-Log라면 날짜도 함께 명시)
```
* Issue card 본문은 등록된 Template 이용

### 변수 이름
* Camel Case
  * clientLogin

### 파일 & 생성자 이름
* Pascal Case
  * ClientSide

### Module Ver.
* node & npm
  * node: v16.14.0
  * npm: v8.3.1
  * React: v17.0.2
  * NestJS: v8.0.0