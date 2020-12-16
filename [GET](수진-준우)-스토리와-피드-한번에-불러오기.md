METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /main| 스토리와 피드 불러오기


- - - 
### res Body
**성공**

```
{
    "status": 200,
    "success": true,
    "message": "Request 성공",
    "data": {
        "stories": [
            {
                "id": 1,
                "storyImage": "https://sopt-27-suzie.s3.ap-northeast-2.amazonaws.com/image/origin/1608070201066.JPEG",
                "storyTitle": "Porto"
            },
            {
                "id": 2,
                "storyImage": "https://sopt-27-suzie.s3.ap-northeast-2.amazonaws.com/image/origin/1608070254757.JPEG",
                "storyTitle": "Venezia"
            },
            {
                "id": 3,
                "storyImage": "https://sopt-27-suzie.s3.ap-northeast-2.amazonaws.com/image/origin/1608070286771.JPG",
                "storyTitle": "Barcelona"
            },
            {
                "id": 4,
                "storyImage": "https://sopt-27-suzie.s3.ap-northeast-2.amazonaws.com/image/origin/1608070320156.JPEG",
                "storyTitle": "Interaken"
            },
            {
                "id": 5,
                "storyImage": "https://sopt-27-suzie.s3.ap-northeast-2.amazonaws.com/image/origin/1608070350422.JPEG",
                "storyTitle": "Prague"
            }
        ],
        "feeds": [
            {
                "id": 1,
                "feedImage": "http://placeimg.com/128/128",
                "feedTitle": "퇴근하고 한강에서 만나요, 한강 취미",
                "feedContents": "남는 시간에 붜하지?",
                "bookmarkCount": 237,
                "isBookmarked": true,
                "TagId": 5
            },
            {
                "id": 2,
                "feedImage": "http://placeimg.com/128/128",
                "feedTitle": "가을향 가득한 전어 요리를 먹으러 가",
                "feedContents": "오늘은 뭘 먹지? 전어를 먹을까 맛있겠지 전어",
                "bookmarkCount": 123,
                "isBookmarked": false,
                "TagId": 5
            },
            {
                "id": 3,
                "feedImage": "http://placeimg.com/128/128",
                "feedTitle": "혜화동 맛집추천",
                "feedContents": "어머 여긴 꼭 가봐야해",
                "bookmarkCount": 12,
                "isBookmarked": false,
                "TagId": 1
            },
            {
                "id": 4,
                "feedImage": "http://placeimg.com/128/128",
                "feedTitle": "충무로&장충동 맛집모음",
                "feedContents": "하얀집 말고도 많아요!!",
                "bookmarkCount": 13,
                "isBookmarked": false,
                "TagId": 1
            },
            {
                "id": 5,
                "feedImage": "http://placeimg.com/128/128",
                "feedTitle": "컨트롤바디 들어보셨나요?",
                "feedContents": "등산번개가 열린답니다",
                "bookmarkCount": 11,
                "isBookmarked": true,
                "TagId": 2
            }
        ]
    }
}
```
**게시글에 대한 질문 가져오기 실패**
```
{
    "status": 400,
    "success": false,
    "message": "실패"
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```