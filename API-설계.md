## 1. 사용자 API
**1.1 회원 가입**
- method: `POST`
- endpoint: `/api//users`
```JavaScript
{
    name: '이광규',
    email: 'gglee@naver.com',
    password: '1234',
    phone: '01012345689',
    userType: 'CUSTOMER'
}
```
<br>

**1.2 회원정보 수정**
- method: `PUT`
- endpoint: `/api//users/{userId}`
```JavaScript
{
    name: '이광규',
    email: 'gglee@naver.com',
    password: '1234',
    phone: '01012345689',
    userType: 'CUSTOMER'
}
```

<br>

**1.3 로그인**
- method: `POST`
- endpoint: `/api/users/login`
```JavaScript
{
    email: 'gglee@naver.com',
    password: '1234'
}
```

**1.4 로그아웃**
- method: `POST`
- endpoint: `/api/users/logout`
```JavaScript
{
    email: 'gglee@naver.com'
}
```
