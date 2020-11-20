list/카테고리/<int:cc_id>/apply/success/

#여기는 딱히 보내줄게 없는데 혹시 몰라서 일단 recruit_format GET

GET /list/academy/3/apply/success/

HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "rf_id": "1format",
        "number": 1,
        "Type": "3",
        "club_id": -3,
        "user_id": 0,
        "document": "OrderedDict([('좋아하는 영화는?', ''), ('좋아하는 음식은?', '')])"
    }
]