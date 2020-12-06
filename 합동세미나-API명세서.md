# 😜 base url : 3.34.74.249:3000

```http
GET /users
```
####
## Request Header

```json
{
    "Content-Type": "application/json"
}
```



#### ㅤ
## Response
> Success : 200
```json
{
    "status": 200,
    "success": true,
    "message": "전체 회원 조회 성공",
    "data": [
        {
            "id": 1,
            "name": "Sicei",
            "nickName": "Sicei",
            "email": "sicei@gmail.com",
            "phoneNumber": "821091667604",
            "mbti": "ENFJ",
            "job": "Graphic Designer",
            "image": "https://sopt-27-jinho.s3.ap-northeast-2.amazonaws.com/images/weare/%25E1%2584%2589%25E1%2585%25A5%25E1%2586%25BC%25E1%2584%2580%25E1%2585%25A9%25E1%2586%25AB.JPG"
        },
        {
            "id": 2,
            "name": "Jonie",
            "nickName": "Jonie",
            "email": "jonie@gmail.com",
            "phoneNumber": "821072739473",
            "mbti": "INFP",
            "job": "UI/UX Designer",
            "image": "https://sopt-27-jinho.s3.ap-northeast-2.amazonaws.com/images/weare/%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25BC%25E1%2584%258B%25E1%2585%25B5%25E1%2586%25AB.jpg"
        },
        {
            "id": 3,
            "name": "Delimanzu",
            "nickName": "Manzu\nManzu\nManzu\n\nManzu",
            "email": "delimazu@gmail.com",
            "phoneNumber": "821092738394",
            "mbti": "ENFP",
            "job": "BX Designer",
            "image": "https://sopt-27-jinho.s3.ap-northeast-2.amazonaws.com/images/weare/%25E1%2584%2586%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%258C%25E1%2585%25AE.png"
        },
        {
            "id": 4,
            "name": "Jamin",
            "nickName": "Jamin",
            "email": "jamin@naver.com",
            "phoneNumber": "821066538889",
            "mbti": "ISTJ",
            "job": "UX Designer",
            "image": "https://sopt-27-jinho.s3.ap-northeast-2.amazonaws.com/images/weare/%25E1%2584%258C%25E1%2585%25A2%25E1%2584%2586%25E1%2585%25B5%25E1%2586%25AB.jpg"
        },
        {
            "id": 5,
            "name": "Android",
            "nickName": "Andrew",
            "email": "androidlover@hotmail.com",
            "phoneNumber": "821022839948",
            "mbti": "ESTJ",
            "job": "Visual Director",
            "image": "https://sopt-27-jinho.s3.ap-northeast-2.amazonaws.com/images/weare/%25E1%2584%2592%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25AE%25E1%2586%25AB.jpg"
        },
        {
            "id": 6,
            "name": "Tetimii",
            "nickName": "Tetim",
            "email": "zzinia00@naver.com",
            "phoneNumber": "821076379994",
            "mbti": "ENFP",
            "job": "Art Director",
            "image": "https://sopt-27-jinho.s3.ap-northeast-2.amazonaws.com/images/weare/%25E1%2584%2589%25E1%2585%25A6%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25B7.jpg"
        }
    ]
}

```
> Fail : 500
```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 오류"
}
```