METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /main/story| 스토리 불러오기


- - - 
### res Body
**성공**

```
{
    "status": 200,
    "success": true,
    "data": [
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
    ]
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