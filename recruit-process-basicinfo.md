# recruit/process/basicinfo/

* recruit/selection 밑에 2개 정보랑 같이 주세요
* (("1","면접전형"),("2","서류전형"),("3","면접+서류전형")),  
*    해당클럽의 아이디 : 음의 정수
 
면접전형이면 => 1, 서류전형 => 2, 면접+서류전형 => 3  
+  
해당클럽의 아이디 

*  예시)   
[  
{  
"type":"1"  
"cc_id" : -1  
}  
]  

---------------------------------------------
### ※ POST로 넘겨주실 떄 json 파일 형태

{  
 
    "number": "20",  
    "region": "서울시 성북구",  
    "target": "대학생",  
    "time": "매주 목요일",  
    "mainURL": "https://www.naver.com/",
    "detail": "OrderedDict([('name', 'tave 100기를 모집합니다'), ('detail_page', '안녕하세요! 제 4차 산업혁명 연구 동아리 TAVE에서 6기 회원을 모집합니다.커리큘럼은 4차산업혁명 관련 세션과 스터디 그리고 프로젝트로, 4차 산업혁명에 관한 시야를 넓힐 수 있고 자신의 실력을 향상시킬 수 있도록 \\n구성했습니다.또한 다양한 분야의 사람들과 교류하며 네트워크를 형성할 수 있습니다!전체 오프라인 모임은 한강 Ice Breaking, OT, 컨퍼런스 총3번 \\n진행되며 스터디 및 프로젝트 활동은 팀별로 소규모로 진행됩니다.\\n자세한 내용은 TAVE 카카오톡 플러스 친구를 통해 문의 바랍니다.\\n\\n▼ 컨퍼런스 동영상https://www.youtube.com/channel/UCLEXVED0YBiMCl7tFCSD7cQ\\n▼ 컨퍼런스 자료\\nhttps://blog.naver.com/t-ave/221994568807')])",
    "poster": "p1",
    "card_image": "['c1', 'c2', 'c3', 'c4', 'c5']",
    "club_id": -1,
    "types": "2"
}

types는 서류전형할떄 그 type입니다
