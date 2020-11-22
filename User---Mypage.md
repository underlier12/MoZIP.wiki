<li> mypage/<int:user_id>/ </li>
user_id 일치시 GET 허용
[
    { //나의 프로필
        "group": "g1",
        "name": "홍길동",
        "education": "OrderedDict([('school', '멍멍대학교'), ('major', '예돌예돌학과')])", //아래에 school과 major로 풀어 나오므로 무시
        "grader": "gr1",
        "states": "s1",
        "birthday": "19990342",
        "telephone": "010839849353",
        "email": "tutu@naver.com",
        "address": "경기도 성남시",
        "self_image": "dd",
        "user_id": 1,
        "school": "멍멍대학교", //education 파트
        "major": "예돌예돌학과"
    },
    [//내가 지원한 동아리의 club_id 리스트
        -1,    
        -2
    ],
    [
        [//내가 소속된 동아리의 이름, 설명, 이미지 리스트
            "Tave0",        
            "국내 최초 4차 산업 혁명 동아리",
            "image0"
        ],
        [
            "Tave1",
            "국내 최초 5차 산업 혁명 동아리",
            "image1"
        ]
    ],
    [//개설 요청한 동아리의 이름,설명,상태(미확인,승인,승인불가로 구분됨) 리스트
        [
            "new club",
            "안녕하세요 새로운 클럽,new club입니다.",
            "승인"
        ]
    ]
]
<li> mypage/<int:user_id>/edit/ </li>
-user_id 일치시 GET,POST,PUT 허용

{
    "group": "g1",
    "name": "홍길동",
    "education": "OrderedDict([('school', '멍멍대학교'), ('major', '예돌예돌학과')])", //아래에 school, major로 사용하므로 무시
    "grader": "gr1",
    "states": "s1",
    "birthday": "19990342",
    "telephone": "010839849353",
    "email": "tutu@naver.com",
    "address": "경기도 성남시",
    "self_image": "dd",
    "user_id": 1,
    "school": "멍멍대학교", //education 부분
    "major": "예돌예돌학과"
}


<li> mypage/<int:user_id>/status/</li>
-user_id 일치시 GET허용

![mypage_introduction](https://github.com/underlier12/MoZIP/blob/develop/back/images/mypage/mypage_status.PNG)


<li> mypage/<int:user_id>/introduction/ </li>
-user_id 일치시 GET,POST,PUT 허용

![mypage_introduction](https://github.com/underlier12/MoZIP/blob/develop/back/images/mypage/my_page_introduction.PNG)


<li> mypage/<int:user_id>/-<int:ci_id>/notice/ </li>


-ci_id 일치시 GET 허용


