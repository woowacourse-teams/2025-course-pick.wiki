# 기본 역할

## Mongo

### 개발자, 서비스

테이블 DROP을 제외하였고, `find`, `insert`, `update`, `remove` 등 기본적인 CRUD와 더불어 컬렉션 생성과 인덱스 생성 권한을 부여함.

```jsx
db.createRole({
  role: "readWriteNoDrop",
  privileges: [
    {
      resource: { db: "coursepick", collection: "" },
      actions: [
        "find", "insert", "update", "remove",
        "createCollection", "createIndex"
      ]
    }
  ],
  roles: []
})

## 서비스(Spring)용
db.createUser({
  user: "coursepick-app",
  pwd: "password",
  roles: [{ role: "readWriteNoDrop", db: "coursepick" }]
})

## 개발자(developer)용
db.createUser({
  user: "coursepick-user",
  pwd: "password",
  roles: [{ role: "readWriteNoDrop", db: "coursepick" }]
})
```

## MySQL

### 개발자

현재 배치 관련 테이블만 존재하기 때문에 CUD를 할 상황이 발생하지 않아 조회 권한만 부여함.

```sql
CREATE role 'readOnly';

GRANT SELECT ON coursepick.* TO 'readOnly';

CREATE USER 'coursepick-user'@'%' IDENTIFIED BY 'password';
GRANT 'readOnly' TO 'coursepick-user'@'%';

SET DEFAULT ROLE readOnly@% TO 'coursepick-user'@'%';

```

### 서비스

배치 관련 작업 중 필요한 기본적인 CRUD 권한 부여함.

```sql
CREATE role 'readWrite';

GRANT SELECT, INSERT, UPDATE, DELETE, INDEX, CREATE, REFERENCES ON coursepick.* TO 'readWrite';

CREATE USER 'coursepick-app'@'%' IDENTIFIED BY 'password';
GRANT 'readWrite' TO 'coursepick-app'@'%';

SET DEFAULT ROLE readWrite@% TO 'coursepick-app'@'%';

```

### 사용자 권한 확인

```sql
SHOW GRANTS FOR '사용자계정'@'호스트';

```

개발자 간 개발자 계정 사용 교육을 실시하였음.

# 계정 분리 이외의 방법

우리 팀에서 조사한 DB 권한을 관리하는 방법은 다음과 같다.

1. DB 서버와 연결되는 방화벽/중계기 EC2로 접근제어
EC2를 새로 만들어야 한다는 점에서 비용적으로 불리하며, 이러한 환경을 구성하기 위해 추가적인 학습이 필요하며, 복잡성이 증가하여 선택하지 않았다. 
2. 메인 DB와 개발자용 서브 DB로 나누어 개발자용 서브 DB에 접속하기
메인 DB와 서브 DB로 나누어 관리할 시 매번 데이터베이스를 서로 동기화 해야하기 때문에 현재 계정 분리의 방법보다 기술적인 비용이 크다고 생각했다. 그리고, 이러한 경우는 보통 트랜잭션 DB와 조회용 DB를 나누어 관리하여 응답 처리 속도를 높이는 방법이라 지금은 필요없는 상황이라 생각하여 선택하지 않았다.