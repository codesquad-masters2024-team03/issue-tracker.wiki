# url은 소문자로 작성할 것
## [예시]

|행위 | 메서드| URL|
|-- | --| --|
|전체 목록 조회 | GET| /members|
|등록/생성 | POST| /members|
|조회 | GET| /members/{id}|  
|수정 | PUT| /members/{id}|
|삭제 | DELETE| /members/{id}|


## [이슈]

|행위 | 메서드| URL|
|-- | --| --|
|목록 조회하기(필터하기) | GET| /issues?filter={필터링 문자열(ex: is:issue is:open)}|
|이슈 개수 가져오기 | GET| /issue/count?flag={open/close/all}|
|열기 | POST| /issues/open|  
|닫기 | POST| /issues/close|
|생성 | DELETE| /issues|
|담당자 추가 | POST| /issues/assignee|
|레이블 추가 | POST| /issues/labels|
|마일스톤 지정하기 | PATCH| /issues/milestone|
|제목 편집 | PUT| /issues/title|
|이슈 상세 가져오기 | GET| /issues/{id}|

## [코멘트]

|행위 | 메서드| URL|
|-- | --| --|
|생성 | POST| /comments|
|편집 | PUT| /comments|

## [라벨]

|행위 | 메서드| URL|
|-- | --| --|
|생성 | POST| /labels|
|수정 | PUT| /labels/{id}|
|삭제 | DELETE | /labels/{id}|  
|목록 | GET| /labels|

## [회원]
|행위 | 메서드| URL|
|-- | --| --|
|회원가입 | POST| /members|
|정보 수정 | PUT| /members/{id}|
|탈퇴 | DELETE| /members/{id}|  
|로그인 | POST| /members/login|
|로그아웃 | POST| /members/logout|
|프로필 보기 | GET| /members/{id}|

## [회원]
|행위 | 메서드| URL|
|-- | --| --|
|회원가입 | POST| /members|
|정보 수정 | PUT| /members/{id}|
|탈퇴 | DELETE| /members/{id}|  
|로그인 | POST| /members/login|
|로그아웃 | POST| /members/logout|
|프로필 보기 | GET| /members/{id}|

## [마일스톤]
|행위 | 메서드| URL|
|-- | --| --|
|생성 | POST| /milestone|
|수정 | PUT| /milestone/{id}|
|삭제 | DELETE| /milestone/{id}|  
|닫기 | POST| /milestones|
|목록| GET| /milestones|


*issue 열기와 닫기는 post
- 열기 -> POST /issues/open
- 닫기 -> POST /isseus/close

*현재 상태를 수정
- 유저 로그인 ->POST /members/login
- 유저 로그아웃 ->POST /members/logout