## 1. 사용자 API
**1.1 회원 가입**
- `[POST] /api/users`
```JavaScript
// request body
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
- `[PUT] /api/users/{userId}`
```JavaScript
// request body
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
- `[POST] /api/users/login`
```JavaScript
// request body
{
    email: 'gglee@naver.com',
    password: '1234'
}
```

**1.4 로그아웃**
- `[POST] /api/users/logout`
```JavaScript
// request body
{
    email: 'gglee@naver.com'
}
```

**1.5 내 정보 조회**
- `[GET] /api/users/{userId}`

## 2. 상품 API
**2.1 상품 목록 조회**
- `[GET] /api/products`