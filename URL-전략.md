# url은 소문자로 작성할 것
## [예시]

|행위 | 메서드| URL|
|-- | --| --|
|전체 목록 조회 | GET| /members|
|등록/생성 | POST| /members|
|조회 | GET| /members/{id}|  
|수정 | PUT| /members/{id}|
|삭제 | DELETE| /members/{id}|

*issue 열기와 닫기는 post
- 열기 -> POST /issues/open
- 닫기 -> POST /isseus/close

*현재 상태를 수정
- 유저 로그인 ->POST /members/login
- 유저 로그아웃 ->POST /members/logout