# Exception

## SQL Exception

#### #SQLException

- [원인파악]
  - MySQL 8.0.4부터 MySQL 서버의 기본 인증 플러그인을 mysql_native_password에서 caching_sha2_password로 변경
- [해결방안]
  - MySQL 버전과 같은 `mysql-connector-java` 버전을 사용
  - jdbc:mysql://localhost:3306/connectdb?verifyServerCertificate=false&useSSL=true
    - `verifyServerCertificate`
      - false
    - `useSSL`
      - true

```java
java.sql.SQLException: Unable to load authentication plugin 'caching_sha2_password'.
```

#### #SQLSyntaxErrorException

- [원인파악]
  - `save` 에서 발생하는 에러
  - insert into DICT_GROUP_TB (active_fl, created_dt, depth, desc, disp_nm, disp_ord, editor, enable_fl, group_cd, group_path, service_sq, updated_dt, writer, group_sq) values (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
  - SQL Error: 1064, SQLState: 42000
- [해결방안]
  - @Column(name="`desc`")

```java
java.sql.SQLSyntaxErrorException: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'desc, disp_nm, disp_ord, editor, enable_fl, group_cd, group_path, service_sq, up' at line 1
```





#### #IllegalArgumentException

- [해결방안]
  - Entity와 Query의 데이터형이 맞지 않을 때 발생

```java
Parameter value [1] did not match expected type [java.lang.Short (n/a)]; nested exception is java.lang.IllegalArgumentException: Parameter value [1] did not match expected type [java.lang.Short (n/a)]
```

