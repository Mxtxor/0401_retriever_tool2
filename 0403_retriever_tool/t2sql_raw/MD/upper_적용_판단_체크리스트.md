# upper() 적용 판단 체크리스트

- 작성 일시: 2026-04-06 13:31
- 작성 대상:
  - `0401_retriever_tool2/0403_retriever_tool/t2sql_raw/MD/t2s/retriever_tool.py`
  - `0401_retriever_tool2/0403_retriever_tool/t2sql_raw/MD/t2s/retriever.py`
  - `0401_retriever_tool2/0403_retriever_tool/glue_query/glue_query_0403.py`
- 목적:
  - OpenSearch/Glue 적재 경로에서 영문 대소문자 정규화 기준을 문서화한다.
  - `upper()`를 전역 적용하지 않고, exact match 위험이 있는 식별자 필드만 선별 적용하기 위한 기준을 남긴다.

## Phase 1. 결론

- 전부 `upper()` 하는 방식은 권장하지 않는다.
- `term + .keyword` 또는 SQL exact match 구간에서 쓰이는 영문 식별자 필드만 `upper()` 적용 후보로 본다.
- 자연어 검색어, 설명문, `text`, `content`, `search_text`, 한글 중심 분류값은 기본적으로 `upper()` 대상이 아니다.

## Phase 2. 판단 체크리스트

### 1. `upper()` 적용 후보로 보는 조건

- 현재 비교가 exact match인지 확인한다.
  - 예: `term` + `.keyword`
  - 예: SQL `=` 비교
- 값의 성격이 영문 식별자인지 확인한다.
  - 예: `word_phys_nm`, `col_phys_nm`, `tbl_phys_nm`, `table_id`
- 인덱스 또는 소스 적재 규칙이 uppercase 통일인지 확인한다.
- mixed case가 아니라 실제 저장값이 uppercase로 고정되어 있는지 확인한다.

### 2. `upper()`를 바로 적용하지 않는 조건

- 값이 자연어 검색어다.
- 값이 설명문 또는 표시용 텍스트다.
- 값이 한글 중심이라 `upper()` 실익이 거의 없다.
- 인덱스에 mixed case 데이터가 남아 있을 가능성이 있다.

### 3. 적용 우선순위

- 1순위:
  - exact filter에 직접 쓰이는 영문 물리명
- 2순위:
  - exact 비교에 재사용될 가능성이 높은 composite identifier
- 3순위:
  - 영문 subject/topic 값처럼 데이터 분포 확인 후 조건부 적용이 필요한 분류값

## Phase 3. 현재 코드 기준 해석

### 1. `retriever_tool.py`

- `_glossary_match_filter()`는 `term` + `.keyword`와 `match_phrase`를 함께 사용한다.
- 이 구조에서 `.keyword` 경로는 일반적으로 저장된 값의 대소문자와 정확히 맞아야 한다.
- 다만 현재 `document_type`, `sjct_are_cls_nm`는 한글 중심이라 `upper()` 효과가 제한적이다.
- 이미 `_build_code_name_candidates()`는 `word_phys_nm`를 `upper()`로 정규화해 후보 컬럼명을 만든다.

### 2. `retriever.py`

- `relevant_schema()`는 `metadata.sjct_are_cls_nm.keyword`, `metadata.tbl_lgcl_nm.keyword`에 `term` 필터를 건다.
- 이 중 `sjct_are_cls_nm`는 영어 토픽만 있는 경우에만 조건부로 `upper()`를 검토할 만하다.
- `tbl_lgcl_nm`는 논리명 성격이라 기본적으로 전역 `upper()` 대상은 아니다.

### 3. `glue_query_0403.py`

- `build_schema_lookup_sql()`는 `col_phys_nm = {word_phys_nm}` exact match를 수행한다.
- `build_column_probe_sql()`는 `UPPER(column_name)`와 `LOWER(table_schema/table_name)`를 사용해 카탈로그 확인 쪽은 어느 정도 case를 흡수한다.
- `build_name_column_candidates()`와 `resolve_code_name_metadata_key()`는 `word_phys_nm` 기준 후보 컬럼명을 uppercase로 맞춰 탐색한다.
- 따라서 물리 식별자 경로는 현재도 `upper()` 친화적이며, 후속 조회 값도 같은 규칙으로 맞추는 편이 안전하다.

## Phase 4. 적용 권장 방식

### 1. 추천 방향

- 전역 `query.upper()`는 피한다.
- 식별자 전용 normalize helper를 두고, exact match 직전에만 적용한다.
- 적용 대상은 high confidence 필드부터 시작한다.

### 2. 운영 체크 순서

- 인덱스 `.keyword` 값 분포를 먼저 확인한다.
- 값이 전부 uppercase면 조회 값도 uppercase로 맞춘다.
- mixed case가 섞여 있으면 즉시 단일 `upper()`로 고정하지 말고, 원본값과 uppercase 값을 함께 허용하는 완충 구간을 둔다.

## Phase 5. 비적용 권장 필드

- `query`
- `text`
- `content`
- `search_text`
- `word_lgcl_nm`
- `word_eng_nm_cntt`
- `word_hngl_cntt`
- `document_type`
- `tbl_lgcl_nm`

## 현재 코드 기준 upper 적용 후보 필드

| 필드 | 현재 사용 위치 | 적용 우선순위 | 적용 이유 | 적용 메모 |
| --- | --- | --- | --- | --- |
| `word_phys_nm` | `retriever_tool.py`의 `_build_code_name_candidates()`, `_resolve_glossary_code_name()` / `glue_query_0403.py`의 `build_schema_lookup_sql()` | 높음 | 영문 물리 컬럼명이며 코드명 후보 생성과 schema exact lookup의 기준값으로 사용된다. | 조회 직전 normalize 대상으로 가장 적합하다. |
| `col_phys_nm` | `glue_query_0403.py`의 `build_schema_lookup_sql()` 내부 `col_phys_nm = {word_phys_nm}` | 높음 | schema lookup이 exact match라서 저장값이 uppercase면 조회값도 같은 규칙이 필요하다. | `word_phys_nm`와 같은 규칙으로 묶어 관리하는 편이 안전하다. |
| `tbl_phys_nm` | `glue_query_0403.py`의 `normalize_schema_row()` / 이후 `table_id` 구성에 사용 | 중간 | 영문 물리 테이블명은 후속 exact compare나 identifier 조합에 재사용될 가능성이 높다. | 현재 직접 `term` 비교에 쓰이지 않더라도 식별자 정합성 차원에서 후보로 본다. |
| `table_id` | `glue_query_0403.py`의 `normalize_schema_row()`에서 `schema.table` 형태로 생성 | 중간 | composite identifier라 물리 schema/table 명이 uppercase 규칙이면 함께 맞추는 편이 일관적이다. | exact filter 추가 시 바로 영향이 나는 필드다. |
| `sjct_are_cls_nm` | `retriever_tool.py`의 `_build_glossary_group_filter()` / `retriever.py`의 `relevant_schema()` | 조건부 | 영어 topic 값이 실제 인덱스에 uppercase로 적재된 경우에만 결과 차이를 줄일 수 있다. | 한글 중심 데이터면 실익이 거의 없으므로 분포 확인 후 적용한다. |
