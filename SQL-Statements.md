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