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
![mypage](https://github.com/underlier12/MoZIP/blob/develop/back/images/mypage/my_page.PNG)