
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /profile | 마이페이지 프로필 불러오기

### res Body
**성공**
```
{
    "status": 200,
    "success": true,
    "data": {
        "id": 1,
        "profileImage": "https://sopt-27-suzie.s3.ap-northeast-2.amazonaws.com/image/origin/1608070254757.JPEG",
        "userName": "이수진",
        "userEmail": "suzieep@gmail.com"
    }
}
```
**실패**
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