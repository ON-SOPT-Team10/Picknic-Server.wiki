
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
PUT | /bookmark/:feedId | 피드 북마크 on/off 토글하기

### res Body
**성공**
```
{
    "status": 200,
    "success": true,
    "message": "Request 성공"
}
```
**실패 - 존재하지 않는 feedId를 보낸 경우**
```
{
    "status": 400,
    "success": false,
    "message": "잘못된 인덱스 접근입니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```