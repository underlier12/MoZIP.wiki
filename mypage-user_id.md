**<li> mypage/<int:user_id>/ </li>**
user_id 일치시 GET 허용
[<br>
    { //나의 프로필<br>
        "group": "g1",<br>
        "name": "홍길동",<br>
        "grader": "gr1",<br>
        "states": "s1",<br>
        "birthday": "19990342",<br>
        "telephone": "010839849353",<br>
        "email": "tutu@naver.com",<br>
        "address": "경기도 성남시",<br>
        "self_image": "dd",<br>
        "user_id": 1,<br>
        "education": {<br>
            "school": "멍멍대학교",<br>
            "major": "예돌예돌학과"<br>
        }<br>
    },<br>
        "apply_list": {<br>
            "applying": [<br>
                -1,<br>
                -3<br>
            ],<br>
            "applied": [<br>
                -2,<br>
                -4,<br>
                -5,<br>
                -6<br>
            ]<br>
        }<br>
    },<br>
    {//내가 소속된 동아리의 이름, 설명, 이미지 리스트,동아리에서의 나의 직위(owner,guest로 구분)<br>
        "my_club": [<br>
    [<br>
        [<br>
            "Tave0",        <br>
            "국내 최초 4차 산업 혁명 동아리", <br>
            "image0"<br>
            "owner" <br>
        ],<br>
        [<br>
            "Tave1",<br>
            "국내 최초 5차 산업 혁명 동아리",<br>
            "image1"<br>
            "guest" <br>
        ]<br>
    ],<br>
}<br>
{<br>
        "clubs_on_approval_process": //개설 요청한 동아리의 이름,설명,상태(미확인,승인,승인불가로 구분됨) 리스트<br>
    [<br>
        [<br>
            "new club",<br>
            "안녕하세요 새로운 클럽,new club입니다.",<br>
            "승인"<br>
        ]<br>
    ]<br>
]
}
]
**<li> mypage/<int:user_id>/edit/ </li>**
-user_id 일치시 GET,POST,PUT 허용<br>

{<br>
    "group": "g1",<br>
    "name": "홍길동",<br>
    "grader": "gr1",<br>
    "states": "s1",<br>
    "birthday": "19990342",<br>
    "telephone": "010839849353",<br>
    "email": "tutu@naver.com",<br>
    "address": "경기도 성남시",<br>
    "self_image": "dd",<br>
    "user_id": 1,<br>
    "education": {<br>
            "school": "멍멍대학교",<br>
            "major": "예돌예돌학과"<br>
        }<br>
}<br>


**<li> mypage/<int:user_id>/status/</li>**
-user_id 일치시 GET허용

[<br>
    [<br>
        {<br>
            "user_id": 1,<br>
            "states": "모집중",//모집안함,모집중,서류진행중,면접진행중,회비 입금대기중 으로 구분<br>
        },<br>
       {<br>
            "club_in": <br>
        [<br>
            "30",//모집 인원<br> 
            "서울특별시 마포구",//모임 장소<br>
            [//target<br> 
                "학생",<br>
                "직장인"<br>
            ],<br>
            "시기미정",<br> //모임 시간
            "테이브 모집중"<br> //설명
        ]<br>
     }<br>
    ],<br>


**<li> mypage/<int:user_id>/introduction/ </li>**
-user_id 일치시 GET,POST,PUT 허용
[<br>
    {<br>
        "Q1": "당신은 몇 살입니까?",<br>
        "A1": "저는 22살이에요"<br>
    },<br>
    {<br>
        "Q1": "당신은 어디 사세요??",<br>
        "A1": "저는 서울 성북구에 삽니다."<br>
    },<br>
    {<br>
        "Q1": "무슨 전공이시나요?",<br>
        "A1": "동덕여자대학교 정보통계학과"<br>
    }<br>
]<br>


**<li> mypage/<int:user_id>/-<int:ci_id>/notice/ </li>**


-ci_id 일치시 GET 허용


