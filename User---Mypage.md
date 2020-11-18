<li> mypage/<int:user_id>/ </li>
-작업중
<li> mypage/<int:user_id>/edit/ </li>

![mypage_introduction](https://github.com/underlier12/MoZIP/blob/develop/back/images/mypage/mypage_edit.PNG)

-user_id 일치시 user get,put 허용
<li> mypage/<int:user_id>/status/</li>

![mypage_introduction](https://github.com/underlier12/MoZIP/blob/develop/back/images/mypage/mypage_status.PNG)

-user_id 일치시 user_club get 허용
<li> mypage/<int:user_id>/introduction/ </li>

![mypage_introduction](https://github.com/underlier12/MoZIP/blob/develop/back/images/mypage/my_page_introduction.PNG)

-user_id 일치시 user get,post,put 허용
<li> mypage/<int:user_id>/-<int:ci_id>/notice/ </li>


-ci_id 일치시 recruit_notice get 허용

q1. mypage내에서 권한 부여가 따로 필요한지?<br>
q2. 메인 mypage의 지원이력과 지원현황 db상에서 어떻게 구별해야 할지?<br>
q3. 지금 같이 만들면 안되는 거라면, 또는 전달하고자 하는 바가 있으시다면 어서 말씀해주세요.. 빠른 시일내로 반영하겠습니다.
