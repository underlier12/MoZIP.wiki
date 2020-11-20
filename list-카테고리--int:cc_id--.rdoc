GET /list/academy/3/
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "cc_id": -3,
        "name": "academy_club",
        "information": "공부하는 동아리입니다",
        "category": "c1",
        "foundationdate": "OrderedDict([('year', 2020), ('month', 3), ('day', 27)])",
        "detail_information": "공부하기",
        "self_image": "image1",
        "card_image": "[]",
        "telephone": "01093897343",
        "email": "oooo@naver.com"
    },
    {
        "review": "OrderedDict([('0', '좋은 동아리입니다'), ('1', '추천합니다')])",
        "club_id": -3
    },
    {
        "FAQ": "OrderedDict([('FAQ1', OrderedDict([('0', '언제 활동하나요?'), ('1', '토요일입니다')])), ('FAQ2', OrderedDict([('0', '활동 지역은 언제인가요?'), ('1', '서울입니다')]))])",
        "club_id": -3
    }
]

-----------------------------------------------------------------------------------------------
입력할때 이렇게
{
    "FAQ":{
        "FAQ1":{"0":"언제 활동하나요?", "1":"토요일입니다"},
        "FAQ2":{"0":"활동 지역은 언제인가요?", "1":"서울입니다"}
    },
    "club_id" : "-1"
}

{
    "review":{
        "0":"좋은 동아리입니다",
        "1":"추천합니다"
    },
    "club_id":"-3"
}