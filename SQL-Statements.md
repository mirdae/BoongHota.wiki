# Mysql 서버 start & 로그인
```mysql -uroot -p```
입력 후 비밀번호 입력

# 스키마 생성 및 이동
```sql
CREATE DATABASE BoongHota;
USE BoongHota;
```

# 테이블 생성
```sql
DROP TABLE IF EXISTS store;

CREATE TABLE store (
  ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(45) NOT NULL,
  type enum('boong', 'takoyaki', 'hotteok') NOT NULL,
  longitude VARCHAR(45),
  latitude VARCHAR(45),
  start_time DATETIME,
  end_time DATETIME
);
```

### 테이블 생성되었는지 확인
```sql
SHOW COLUMNS FROM store;
```