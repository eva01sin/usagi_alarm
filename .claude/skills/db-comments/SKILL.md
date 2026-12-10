---
name: db-comments
description: 데이터베이스 스키마·마이그레이션·테이블·컬럼·인덱스를 만들거나 바꿀 때, 또는 그 DB 변경을 검증할 때 로드한다. 한국어 DB 용도 주석(COMMENT ON) 작성 기준, 누락 확인 쿼리, 검증 확인 항목을 담는다.
---

# DB 테이블·컬럼 용도 주석

## 개발 작성 기준

기본 RDB는 PostgreSQL입니다. 프로젝트가 다른 DB를 쓰면 그 DB의 메타데이터 주석 기능(예: MySQL의 `COMMENT`)으로 같은 기준을 적용하고, 어떤 DB로 대체했는지 보고에 적습니다.

- 새로 만들거나 변경하는 모든 객체에 한국어 DB 주석을 답니다. 이름을 반복하는 설명 대신 **무엇을 저장하고 어디에 쓰는지** 적습니다.
  - 테이블(`COMMENT ON TABLE`): 업무 용도, 한 행이 나타내는 것, 데이터가 생기고 사라지는 시점. 프로젝트가 모듈로 나뉘어 있으면 소유 모듈도 적습니다.
  - 컬럼(`COMMENT ON COLUMN`): 모든 컬럼에 업무 용도. 단위·시간대·형식(예: 원 단위 정수, UTC)과 NULL의 의미(값이 없는 이유)를 적습니다.
  - 상태·종류 코드: 실제 허용 값과 각 값의 의미, 값이 바뀌는 흐름. enum 타입이면 `COMMENT ON TYPE`도 답니다.
  - 참조 ID·외래 키: 연결 대상 테이블과 업무 제약(삭제 시 동작 포함). 제약 이름이 의미를 드러내지 못하면 `COMMENT ON CONSTRAINT`를 답니다.
  - 인덱스·뷰·함수·시퀀스는 목적이 이름만으로 분명하지 않으면 `COMMENT ON INDEX`·`VIEW`·`FUNCTION`을 답니다. 부분 인덱스와 유니크 인덱스는 조건의 업무 이유를 적습니다.
  - JSON 컬럼(`jsonb`)은 들어가는 키와 형식을 설명합니다.
- 확인되지 않은 규칙이나 예정 기능을 사실처럼 적지 않습니다. 모르는 값은 추측하지 말고 총괄에게 묻습니다.
- 주석은 DB 메타데이터에 직접 남깁니다. SQL 파일의 `--` 주석이나 별도 문서만으로 대체하지 않습니다. 컬럼 의미나 허용 값이 바뀌면 주석도 같은 마이그레이션에서 갱신합니다.
- 주석은 테이블·컬럼 생성과 같은 마이그레이션에 넣습니다. 이미 적용된 마이그레이션은 수정하지 않고 새 마이그레이션으로 보완합니다. 주석만 추가할 때 타입·길이·NULL·기본값·키·인덱스·데이터를 바꾸지 않습니다.
- 기존 테이블 전체 보완을 요청받으면 대상 스키마의 모든 테이블과 컬럼을 목록화해 누락 없이 처리합니다. 마이그레이션 도구가 관리하는 이력 테이블과 확장(extension)·외부 소유 객체는 대상에 포함하는지 먼저 정하고, 포함하지 않으면 건드리지 않습니다.
- 제출 전 실제 DB에서 빈 주석과 코드·주석 불일치를 확인합니다. 아래 쿼리는 `public` 스키마에서 주석이 없는 테이블과 컬럼을 찾습니다. 결과가 비어야 합니다.

```sql
-- 주석이 없는 테이블
SELECT c.relname AS table_name
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
LEFT JOIN pg_description d ON d.objoid = c.oid AND d.objsubid = 0
WHERE n.nspname = 'public' AND c.relkind IN ('r', 'p') AND d.description IS NULL;

-- 주석이 없는 컬럼
SELECT c.relname AS table_name, a.attname AS column_name
FROM pg_attribute a
JOIN pg_class c ON c.oid = a.attrelid
JOIN pg_namespace n ON n.oid = c.relnamespace
LEFT JOIN pg_description d ON d.objoid = c.oid AND d.objsubid = a.attnum
WHERE n.nspname = 'public' AND c.relkind IN ('r', 'p')
  AND a.attnum > 0 AND NOT a.attisdropped AND d.description IS NULL;
```

- 새 DB(처음부터 마이그레이션)와 기존 DB(업그레이드) 경로를 모두 검증하고, 확인한 테이블·컬럼 수와 구조·데이터 보존 근거를 전달합니다. DB에 접속하지 못했다면 적용 완료로 보고하지 않습니다.

## 검증 확인

기본 RDB는 PostgreSQL입니다. 다른 DB를 쓰는 프로젝트는 그 DB의 메타데이터 주석 기준으로 확인합니다.

- 스키마를 새로 만들거나 변경했다면 대상 테이블과 모든 컬럼에 업무 용도를 설명하는 한국어 DB 주석(`COMMENT ON ...`)이 있는지 확인합니다. SQL 소스 주석이나 문서로 대체되지 않았는지, 상태·종류 코드의 허용 값, 외래 키 연결 대상, 단위·NULL 의미가 실제 정의와 일치하는지 대조합니다.
- 코드값 컬럼의 주석이 실제 CHECK 제약·enum 정의와 같은지, 외래 키와 인덱스의 주석이 필요한 곳에 있는지 확인합니다.
- 주석 보완 마이그레이션이 기존 적용 파일을 바꾸지 않았는지, 타입·길이·NULL·기본값·PK/FK·인덱스·데이터가 보존됐는지 확인합니다. 마이그레이션 도구의 이력 테이블을 포함했다면 도구의 검증 동작도 확인합니다.
- 실제 DB에서 `pg_description`으로 주석이 없는 테이블·컬럼 수를 직접 조회하고(개발 쪽 쿼리와 같은 기준), 누락 수와 확인 범위를 보고서에 남깁니다. 새 DB와 업그레이드 경로의 근거를 검토하고, DB 적용을 확인하지 못했다면 완료로 표시하지 않습니다.
