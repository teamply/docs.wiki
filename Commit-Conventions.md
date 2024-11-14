# 목표
- 프로젝트에서 진행되는 각 작업에 더 많은 정보를 제공하기 위해 Angular Project에서 권장하는 Commit Message Format에 대한 이해

# 커밋 메시지 형식
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

- scope : Commit 변경에 대한 특정 위치
- subject : 변경 내용 주제
- body : 본문, 변경 목적, 참조 근거와 이전 작업과의 구현 차이를 포함
- footer : 바닥글

## 예시
```
feat(#2): 회원 가입 API 구현

- 회원 권한을 표현하는 Role 객체 정의
- 회원 가입 요청 객체 정의
- 권한별 회원 가입 API TC 작성
- 아직 구현되지 않은 user-app 통신 부를 인터페이스로 대체
- user-app 통신 부를 포함하는 회원 가입 처리 Service TC 작성

TODO
- spring-validation을 이용한 입력값 유효성 검증
- http-client를 이용한 user-app의 회원 생성 API와 연동

Closes #2
```

# Commit keyword
| type name | description                   |
| --------- | ----------------------------- |
| feat      | 새로운 기능에 관한 커밋                 |
| enhance   | 기능 개선, 정책 변경으로 인한 기능 수정 등의 커밋 |
| refactor  | 기능 변경이 없는 코드 리팩토링에 관한 커밋      |
| perf      | 성능 개선에 관한 커밋                  |
| test      | 테스트 코드에 관한 커밋                 |
| fix       | 버그 수정에 관한 커밋                  |
| revert    | 잘못된 커밋을 되돌리는 커밋               |
| config    | 프로젝트 환경 설정에 관한 커밋             |
| build     | 빌드 관련 파일 혹은 모듈 설치, 삭제에 관한 커밋  |
| ci        | ci 관련 설정에 관한 커밋               |
| docs      | 문서에 관한 커밋                     |
| style     | 코드 스타일 혹은 포맷 등에 관한 커밋         |
| chore     | 자잘한 수정에 대한 커밋                 |

- [참조 : AngularJS Git Commit Message Conventions](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)
