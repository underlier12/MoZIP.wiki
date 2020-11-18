<li> mypage/<int:user_id>/
-작업중
<li> mypage/<int:user_id>/edit/
-user_id 일치시 user get,put 허용
<li> mypage/<int:user_id>/status/
-작업중
<li> mypage/<int:user_id>/introduction/ <br>
![mypage_introduction](https://github.com/underlier12/MoZIP/blob/develop/back/images/mypage/my_page_introduction.PNG) <br>
-user_id 일치시 user get,post,put 허용
<li> mypage/<int:user_id>/-<int:ci_id>/notice/
-ci_id 일치시 recruit_notice get 허용

q1. mypage내에서 권한 부여가 따로 필요한지?<br>
q2. 메인 mypage의 지원이력과 지원현황 db상에서 어떻게 구별해야 할지?<br>
q3. 지금 같이 만들면 안되는 거라면, 또는 전달하고자 하는 바가 있으시다면 어서 말씀해주세요.. 빠른 시일내로 반영하겠습니다.
q4. 마크다운에서 이미지 어떻게 올리나요
![mypage_introduction](https://github.com/underlier12/MoZIP/blob/develop/back/images/mypage/my_page_introduction.PNG)
이렇게 쓰는게 아닌건가요