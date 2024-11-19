우리 서비스는 Spring Security와 **JWT**를 이용하여 인증/인가 기능을 구현했다.<br/>
이 문서는 백엔드에서 Postman을 사용한 보호된 API를 테스트하는 방법, 프론트엔드에서 JWT를 저장하고 API 호출 시 보내는 방법을 정리하였다.

## 백엔드: Postman을 사용한 보호된 API 테스트
### 보호된 API 호출 흐름
1. 로그인 요청으로 JWT 발급:
- /api/v1/authenticate 엔드포인트에 사용자 자격 증명을 보내 JWT를 발급받는다.
2. JWT를 사용하여 보호된 API 호출:
- 발급받은 JWT를 `Authorization: Bearer <JWT>` 헤더에 포함하여 보호된 API를 호출한다.

## 프론트엔드: React 클라이언트
### 로그인 및 JWT 저장
React 클라이언트는 로그인 시 서버에서 JWT를 받아 브라우저의 localStorage 또는 sessionStorage에 저장한다.
```javascript
const handleLogin = async (email, password) => {
  try {
    const response = await fetch('/api/v1/authenticate', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ email, password }),
    });

    if (response.ok) {
      const data = await response.json();
      localStorage.setItem('jwtToken', data.token); // JWT 저장
      alert('로그인 성공!');
    } else {
      alert('로그인 실패!');
    }
  } catch (error) {
    console.error('Error:', error);
  }
};
```

### 보호된 API 호출
React에서 보호된 API를 호출할 때, 저장된 JWT를 Authorization 헤더에 추가한다.
```javascript
const fetchProtectedData = async () => {
  const token = localStorage.getItem('jwtToken'); // JWT 가져오기

  try {
    const response = await fetch('/api/v1/protected/me', {
      method: 'GET',
      headers: {
        Authorization: `Bearer ${token}`, // JWT를 헤더에 추가
      },
    });

    if (response.ok) {
      const data = await response.json();
      console.log('Protected Data:', data);
    } else {
      console.error('Failed to fetch protected data');
    }
  } catch (error) {
    console.error('Error:', error);
  }
};
```

