# 데모 시나리오
## 1주차
- 목적: IssueTracker의 가장 기본적인 기능인 회원가입 및 로그인, issue 생성 및 전체 목록 조회가 잘 작동하는지 확인

### 회원가입 및 로그인
- Case 1: GitHub으로 로그인을 시도
    - 행동: GitHub 계정으로 로그인
    - 결과: 사용자가 DB에 없으면 DB에 저장 후 로그인

## 2주차

- Case 2: 정상적인 username/password로 회원가입을 시도
    - 값: username은 boostcamp, password는 membership으로
    - 조건: boostcamp라는 사용자가 기존에 존재하지 않아야 함
    - 행동: sign up 버튼을 누름
    - 결과: 회원가입이 완료되어 해당 계정으로 로그인이 가능

- Case 3: 이미 존재하는 username으로 회원가입을 시도
    - 값, 행동: Case 2와 같음
    - 조건: Case 2가 완료됨
    - 결과: 해당 username의 사용자가 존재한다는 메시지 출력 (회원가입 실패)

- Case 4: 비정상적인 username/password로 회원가입을 시도
    - 값: username은 boost, password는 campmembership로
    - 행동: sign up 버튼을 누름
    - 결과: username과 password는 6자리 이상 12자리 이하로 입력해야 한다는 메세지 출력 (회원가입 실패)



### 이슈 작성
- Case 1: 새로운 이슈 작성
    - 값: 제목은 "첫 번째 이슈", 내용은 "IssueTracker에 오신 것을 환영합니다."로
    - 행동: Submit new Issue 버튼 누름
    - 결과: 이슈 작성에 성공하여 전체 이슈 목록에 노출됨

- Case 2: 제목이 입력되지 않은 상태로 작성을 시도
    - 값: 제목은 입력하지 않고, 내용은 "두 번째 Issue 입니다."로
    - 결과: 이슈 작성 버튼이 비활성화 상태

- Case 3: 이슈 작성 취소
    - 행동: Cancel 버튼을 누름
    - 결과: 이슈가 작성되지 않고 이슈 목록 화면으로 이동

### 이슈 목록 확인
- Case 1: 전체 이슈 확인 (이슈 작성 전)
    - 조건: 작성된 이슈가 없음
    - 결과: "Welcome to issues!" 라는 문구가 자리 차지

- Case 2: 전체 이슈 확인
    - 조건: 기존에 작성된 이슈가 있음
    - 결과: 작성했던 이슈들이 목록으로 나타남

- Case 3: 특정 이슈 상세 보기
    - 조건: 기존에 작성된 이슈가 있음
    - 행동: 이슈 목록에서 하나의 이슈를 클릭
    - 결과: 이슈의 제목과 내용이 화면에 표시됨
