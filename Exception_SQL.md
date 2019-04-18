## DB_Exception



#### SQLException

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



#### IllegalArgumentException

- [해결방안]
  - Entity와 Query의 데이터형이 맞지 않을 때 발생

```java
Parameter value [1] did not match expected type [java.lang.Short (n/a)]; nested exception is java.lang.IllegalArgumentException: Parameter value [1] did not match expected type [java.lang.Short (n/a)]
```