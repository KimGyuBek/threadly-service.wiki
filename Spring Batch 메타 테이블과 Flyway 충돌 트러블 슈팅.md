## 문제 상황

### 증상
- Job 실행 시 Spring Batch 자동 스키마 생성과 Flyway 마이그레이션이 충돌
- 테이블 중복 생성 시도, DDL 실행 순서 불일치등의 에러 발생

### 에러 로그
```
org.springframework.jdbc.BadSqlGrammarException: PreparedStatementCallback; bad SQL grammar [SELECT JOB_INSTANCE_ID, JOB_NAME
FROM BATCH_JOB_INSTANCE
WHERE JOB_NAME = ?
 and JOB_KEY = ?]
...
Caused by: org.postgresql.util.PSQLException: ERROR: relation "batch_job_instance" does not exist
  Position: 39
```

---

## 원인 분석
### 1. 스키마 소유관 이원화
- DB 스키마는 Flyway가 버전 관리 및 생성/변경하도록 운영중
- 동시에 Spring Batch가 기본 메타 테이블 생성을 시도

### 2. 충돌로 인한 테이블 미생성
- 에러 로그 중`batch_job_instance does not exist`: Batch가 Job 정보를 조회하려 했으나 테이블이 없어서 오류가 발생한다.
- 두 설정이 충돌하여 Spring Batch가 기본 메타 테이블을 생성하지 못한 상태에서 Batch가 실행되어 오류가 발생

---

## 해결 과정
## 1단계: 배치 자동 초기화 설정 OFF
```yaml
spring:
  batch:
    jdbc:
      initialize-schema: never
```
- Spring Batch가 자동으로 테이블 생성을 하지 않도록 제한한다.
- 스키마 생성 권한은 Flyway가 가지고 있다.

---

## 2단계: Spring Batch 메타 테이블 생성을 Flyway로 이관
### DB 타입에 맞는 Spring Batch 메타 테이블 스키마를 Flyway 마이그레이션 파일로 등록
[Spring Batch 공식 문서](https://docs.spring.io/spring-batch/reference/schema-appendix.html#metaDataSchema)에서 제공하는 SQL 스크립트를 참고하여 Flyway 마이그레이션 파일 생성

<details>
<summary>V19_create_spring_batch_tables.sql</summary>

```sql
CREATE TABLE BATCH_JOB_INSTANCE
(
    JOB_INSTANCE_ID BIGINT       NOT NULL PRIMARY KEY,
    VERSION         BIGINT,
    JOB_NAME        VARCHAR(100) NOT NULL,
    JOB_KEY         VARCHAR(32)  NOT NULL,
    constraint JOB_INST_UN unique (JOB_NAME, JOB_KEY)
);

CREATE TABLE BATCH_JOB_EXECUTION
(
    JOB_EXECUTION_ID BIGINT    NOT NULL PRIMARY KEY,
    VERSION          BIGINT,
    JOB_INSTANCE_ID  BIGINT    NOT NULL,
    CREATE_TIME      TIMESTAMP NOT NULL,
    START_TIME       TIMESTAMP DEFAULT NULL,
    END_TIME         TIMESTAMP DEFAULT NULL,
    STATUS           VARCHAR(10),
    EXIT_CODE        VARCHAR(2500),
    EXIT_MESSAGE     VARCHAR(2500),
    LAST_UPDATED     TIMESTAMP,
    constraint JOB_INST_EXEC_FK foreign key (JOB_INSTANCE_ID)
        references BATCH_JOB_INSTANCE (JOB_INSTANCE_ID)
);

CREATE TABLE BATCH_JOB_EXECUTION_PARAMS
(
    JOB_EXECUTION_ID BIGINT       NOT NULL,
    PARAMETER_NAME   VARCHAR(100) NOT NULL,
    PARAMETER_TYPE   VARCHAR(100) NOT NULL,
    PARAMETER_VALUE  VARCHAR(2500),
    IDENTIFYING      CHAR(1)      NOT NULL,
    constraint JOB_EXEC_PARAMS_FK foreign key (JOB_EXECUTION_ID)
        references BATCH_JOB_EXECUTION (JOB_EXECUTION_ID)
);

CREATE TABLE BATCH_STEP_EXECUTION
(
    STEP_EXECUTION_ID  BIGINT       NOT NULL PRIMARY KEY,
    VERSION            BIGINT       NOT NULL,
    STEP_NAME          VARCHAR(100) NOT NULL,
    JOB_EXECUTION_ID   BIGINT       NOT NULL,
    CREATE_TIME        TIMESTAMP    NOT NULL,
    START_TIME         TIMESTAMP DEFAULT NULL,
    END_TIME           TIMESTAMP DEFAULT NULL,
    STATUS             VARCHAR(10),
    COMMIT_COUNT       BIGINT,
    READ_COUNT         BIGINT,
    FILTER_COUNT       BIGINT,
    WRITE_COUNT        BIGINT,
    READ_SKIP_COUNT    BIGINT,
    WRITE_SKIP_COUNT   BIGINT,
    PROCESS_SKIP_COUNT BIGINT,
    ROLLBACK_COUNT     BIGINT,
    EXIT_CODE          VARCHAR(2500),
    EXIT_MESSAGE       VARCHAR(2500),
    LAST_UPDATED       TIMESTAMP,
    constraint JOB_EXEC_STEP_FK foreign key (JOB_EXECUTION_ID)
        references BATCH_JOB_EXECUTION (JOB_EXECUTION_ID)
);

CREATE TABLE BATCH_STEP_EXECUTION_CONTEXT
(
    STEP_EXECUTION_ID  BIGINT        NOT NULL PRIMARY KEY,
    SHORT_CONTEXT      VARCHAR(2500) NOT NULL,
    SERIALIZED_CONTEXT TEXT,
    constraint STEP_EXEC_CTX_FK foreign key (STEP_EXECUTION_ID)
        references BATCH_STEP_EXECUTION (STEP_EXECUTION_ID)
);

CREATE TABLE BATCH_JOB_EXECUTION_CONTEXT
(
    JOB_EXECUTION_ID   BIGINT        NOT NULL PRIMARY KEY,
    SHORT_CONTEXT      VARCHAR(2500) NOT NULL,
    SERIALIZED_CONTEXT TEXT,
    constraint JOB_EXEC_CTX_FK foreign key (JOB_EXECUTION_ID)
        references BATCH_JOB_EXECUTION (JOB_EXECUTION_ID)
);

CREATE SEQUENCE BATCH_STEP_EXECUTION_SEQ MAXVALUE 9223372036854775807 NO CYCLE;
CREATE SEQUENCE BATCH_JOB_EXECUTION_SEQ MAXVALUE 9223372036854775807 NO CYCLE;
CREATE SEQUENCE BATCH_JOB_SEQ MAXVALUE 9223372036854775807 NO CYCLE;
```
</details>


애플리케이션 실행 시 Flyway가 마이그레이션 파일을 실행하여 Spring Batch 메타 테이블을 생성한다.

---

## 결론
### 소유권 일원화가 답이다.
- 스키마 생성/변경은 전부 Flyway가 맡고 Spring Batch의 자동 생성은 끄고 마이그레이션 파일으로 관리한다.
- Spring Batch 버전 변경으로 스키마가 변경될 경우, 새 Flyway 마이그레이션 파일로 변경해야한다.

### 고려 사항: DB별 DDL 차이로 인한 실패 유의
예시 로그
```
org.springframework.jdbc.datasource.init.ScriptStatementFailedException: Failed to execute SQL script ... [schema-h2.sql]:
CREATE TABLE BATCH_JOB_INSTANCE ( JOB_INSTANCE_ID BIGINT AUTO_INCREMENT ... )
...
Caused by: org.postgresql.util.PSQLException: ERROR: syntax error at or near "AUTO_INCREMENT"
```
- 원인: H2/MySQL 문법(`AUTO_INCREMENT`)을 PostgreSQL에 적용해서 구문 오류 문제가 발생
- 해결: PostgreSQL에서는 `AUTO_INCREMENT` 대신 `BIGSERIAL`이나 `IDENTITY`를 사용해야한다.

