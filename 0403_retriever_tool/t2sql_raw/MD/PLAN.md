# 용어/코드 적재 Upper 정규화 및 `tbl_phys_nm` 확장 리팩토링 계획

## 요약

- 대상은 문서용 `MD/t2s` 사본이 아니라, 실제 실행 경로의 `agent.py`와 동일 부모 폴더 아래 있는 `t2s/*` 및 `glue_query_0403.py` 기준으로 잡는다.
- 이번 리팩토링 범위는 4가지다.
  - `word_phys_nm`는 적재 전 구간에서 uppercase로 통일
  - schema lookup의 `col_phys_nm` 비교도 uppercase 기준으로 통일
  - 코드명 컬럼(`*_NM`, `*_CD_NM`)을 찾은 경우에만 코드명 값을 uppercase 저장
  - `tbl_phys_nm`를 `metadata.tbl_phys_nm`로 신규 저장하고, uppercase 값으로 `search_text`/`content`/glossary 출력까지 반영
- 예상 소요:
  - 코드 반영 + 테스트/로그 반영: 60분 ~ 90분
  - 실제 재적재 및 샘플 검증 포함: 2시간 ~ 3시간

## 핵심 변경사항

### 1. 적재 정규화 규칙 고정

- `glue_query_0403.py`에 식별자 전용 uppercase helper를 추가한다.
- 이 helper는 공백 정리 후 값이 비어 있지 않을 때만 `upper()`를 적용하고, 자연어 필드에는 사용하지 않는다.
- helper 적용 대상:
  - `word_phys_nm`
  - schema row의 `tbl_phys_nm`
  - schema lookup 시 비교에 사용하는 `col_phys_nm` 기준값
  - 코드 문서의 동적 metadata key로 쓰이는 `word_phys_nm`
- helper 비적용 대상:
  - `word_lgcl_nm`
  - `word_hngl_cntt`
  - `word_eng_nm_cntt`
  - `tbl_lgcl_nm`
  - `document_type`
  - `sjct_are_cls_nm`
  - `table_id`
- `table_id`는 이번 리팩토링에서 생성 규칙을 바꾸지 않는다. 현재처럼 `sch_nm + "." + tbl_phys_nm` 조합을 유지하되, `tbl_phys_nm`가 upper로 정규화되면 그 영향만 반영되게 둔다.

### 2. schema/code lookup 경로 정규화

- `build_schema_lookup_sql()` 또는 그 직전 정규화 경로에서 `word_phys_nm` 비교값을 uppercase로 통일한다.
- schema 쪽 `col_phys_nm` 비교는 case mismatch로 누락되지 않도록 uppercase 기준으로 맞춘다.
- 코드명 후보 탐색(`*_NM`, `*_CD_NM`)은 기존 uppercase 후보 생성 로직을 유지하되, 입력 `word_phys_nm` upper 정규화와 일관되게 묶는다.
- 코드 lookup 결과 처리 규칙:
  - 코드명 컬럼을 찾은 경우: `lookup_code_name` 값을 uppercase로 저장하고, 그 upper 값이 metadata/search_text/content에 반영되게 한다.
  - 코드명 컬럼을 못 찾은 경우: 기존 fallback대로 `code_value`를 코드명 대체값으로 사용하고, 이 fallback 값은 별도 upper 강제를 하지 않는다.

### 3. 메타데이터 계약 확장

- 표준 용어/표준 코드 문서 metadata에 `tbl_phys_nm`를 신규 추가한다.
- `tbl_phys_nm`는 `schema_row["tbl_phys_nm"]`를 uppercase 정규화한 값으로 저장한다.
- 표준 용어/표준 코드의 `search_text`에도 `tbl_phys_nm`를 포함한다.
- 표준 용어/표준 코드의 `content`에도 `테이블물리명` 항목을 추가한다.
- 기존 `tbl_lgcl_nm`, `table_id`, `samp_data_cntt`는 그대로 유지한다.
- 공개 metadata 계약 변경점:
  - 신규 필드: `metadata.tbl_phys_nm`
  - 기존 필드 유지: `metadata.tbl_lgcl_nm`, `metadata.table_id`, `metadata.word_phys_nm`, 동적 코드 key, `code_value`

### 4. glossary 출력 경로 반영

- 실행 경로의 `t2s/retriever.py` 또는 glossary formatter가 있는 실제 런타임 파일에서 normalized glossary metadata에 `tbl_phys_nm`를 추가한다.
- glossary 출력 포맷에도 `tbl_phys_nm`를 노출한다.
- 출력 순서는 테이블 관련 맥락을 유지하도록 아래처럼 고정한다.
  - `tbl_lgcl_nm`
  - `tbl_phys_nm`
  - `table_id`
- `tbl_phys_nm`가 없는 문서는 기존처럼 해당 줄을 생략한다.
- 비즈 문서는 기존 출력 규칙을 유지한다.

## 테스트 및 검증

- 단위 검증 시나리오:
  - 소스 `word_phys_nm`가 소문자/혼합대소문자여도 metadata와 검색문구에는 uppercase로 적재된다.
  - schema lookup이 `col_phys_nm` 대소문자 차이와 무관하게 매칭된다.
  - 표준 용어/표준 코드 metadata에 `tbl_phys_nm`가 추가되고 uppercase로 저장된다.
  - 표준 용어/표준 코드의 `search_text`와 `content`에 `tbl_phys_nm`가 포함된다.
  - 코드명 컬럼을 찾은 경우 코드명은 uppercase로 저장/노출된다.
  - 코드명 컬럼을 못 찾은 경우 fallback은 기존처럼 `code_value`를 사용하고 동작이 깨지지 않는다.
  - glossary 포맷 출력에 `tbl_phys_nm`가 `tbl_lgcl_nm` 뒤, `table_id` 앞에 출력된다.
  - 비즈 문서 출력은 회귀 없이 유지된다.
- 적재 후 샘플 검증:
  - OpenSearch 샘플 문서에서 `metadata.word_phys_nm`, `metadata.tbl_phys_nm`가 uppercase인지 확인
  - 코드 문서에서 동적 key가 uppercase `word_phys_nm` 기준으로 저장되는지 확인
  - `search_text`/`content`에 `tbl_phys_nm`가 들어갔는지 확인
- 구현 시 리팩토링 이력은 프로젝트 규칙대로 각 `edit_log.md`에 분 단위 시각으로 기록한다.

## 가정 및 기본값

- 실제 구현 대상은 실행 레포의 부모 폴더 기준 `agent.py`와 sibling `t2s/*`이며, 현재 보이는 `MD/t2s` 사본은 변경 대상에서 제외한다.
- `tbl_phys_nm`는 metadata 전용이 아니라 검색과 출력에도 함께 반영한다.
- `code_name` upper 적용은 “명칭 컬럼을 찾은 경우”에만 수행하고, fallback `code_value`는 기존 의미를 유지한다.
- 이번 리팩토링에서는 `tbl_lgcl_nm`, `document_type`, `sjct_are_cls_nm`, `table_id`의 정규화 정책은 바꾸지 않는다.
