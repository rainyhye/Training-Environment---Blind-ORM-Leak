# Training-Environment---Blind-ORM-Leak

## 시나리오
사내 사용자 검색 시스템이 새로 배포되었습니다.  
개발팀은 유연한 검색 기능을 추가했다고 자랑하지만, 관리자 메모는 외부에 노출되지 않는다고 믿고 있습니다.  
정말 그럴까요?

***

## 서비스 정보
| 항목 | 값 |
|------|----|
| Web App | http://localhost:8080 |
| 목표 | 관리자 계정의 비밀 메모에 저장된 플래그 획득 |

***

## 환경 실행

```bash
docker compose up -d --build
```

***

## 목표
서버의 `admin.secret_note`에 저장된 플래그 `WSL{...}` 를 획득하세요.
