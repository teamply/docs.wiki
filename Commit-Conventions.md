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
enhance(#2): 사용자 요청 헤더의 JWT 토큰 검증 방식 변경

모든 요청의 최초 진입점이 되는 Gateway의 각 요청의 권한별 인가 처리를 위해 spring-security를 적용하고, 기존 filter 기반의 인증/인가 처리 방식을 security 기반의 인증/인가 처리 방식으로 변경
- AS-IS : Gateway Filter 기반의 Custom JwtAuthenticateFilter
- TO-BE : ServerSecurityContextRepository 기반의 Custom SecurityContextRepository

기존 GatewayFilter 기반으로 작성된 인증/인가 로직이 Custom SecurityContextRepository로 이관됨에 따른 Custom Filter 제거
- AllowsAllRequestFilter
- JwtAuthorizationFilter

각 micro-service로의 routing 시 적용이 필요한 인증 필터를 수동으로 명시하던 정책 제거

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
