**campusname** : Campus Dropdown의 순서 지정을 코드 안에서 할 수 있도록 함
- includes.campus-name.blade 추가, master.blade 변경

***


**xnickname** : 사용할 수 없는 닉네임으로 회원가입 할 수 없도록 변경.
- Migration 및 Seeder 변경, UserController@signupUser 변경


***

**loginFlow** : 이메일, 페이스북 로그인 플로우 수정(xnickname rebase)
- Nickname column에서 unique 제거
- user table에 enum(email, facebook) column 추가하여 이메일로 회원가입 시나 페이스북 첫 로그인 시에 적용
- 이미 user table에 존재하는 row는 artisan command를 이용하여 enum에 정보 입력
- 위에서 언급한 command에 email, facebook이 연동되어 있는 user에 한해서 enum을 null로 입력하여 따로 관리하도록 함
- profile의 자기소개 수정 일부
- 위의 변화에 따라 DB Save 부분에 변화가 생김

***


**draftCleaner** : street_snaps table에서 draft를 하루에 한번 20개씩 삭제함 (오전 4시)
- Dispatcher Composer를 설치하여 ScheduledCommand를 만들어 Scheduling

***


**pictorialModify** : pictorial의 순서를 재설정하는 command 추가

***


**snapjpg** : 포스트할 때 jpg만 업로드하기
- StreetSnapEditController에 jpg사진만 업로드하는 validationRules 추가
- public/admin-assets/street-snap/editor.379522f6e3.js에 jpeg가 아닌 다른 파일을 업로드할 경우 나타낼 메시지 추가