# Edit Log

---

## 2026-04-06 16:10

### 변경 파일
- `t2sql_raw/MD/glossary_select_table_리팩토링_as_is_to_be.md`
- `t2sql_raw/MD/edit_log.md`

### 변경 내용: `select_table` glossary 리팩토링 비교 문서 추가

**변경 구체 사유**
- 이번 리팩토링은 `retriever_tool.py`, `topic_decision_graph.py`, `state_types.py`에 걸쳐 반영되어 있어, 수정 위치와 as-is / to-be 차이를 한 문서에서 바로 확인할 수 있는 비교 자료가 필요했음
- 주니어 개발자가 변경 의도와 실제 코드 반영 지점을 빠르게 따라갈 수 있도록 문서화가 필요했음

**구체 변경 내용**
- `glossary_select_table_리팩토링_as_is_to_be.md` 문서를 신규 작성
- 변경된 폴더와 파일 목록을 정리
- 전체 동작 흐름의 as-is / to-be 차이를 단계별로 비교
- `retriever_tool.py`, `topic_decision_graph.py`, `state_types.py`의 역할과 변경 전/후 상태를 파일별로 요약
- 핵심 함수 시그니처와 상태값 흐름 차이를 코드 블록으로 정리

**영향 받는 파일 및 로직**
- `t2sql_raw/MD/glossary_select_table_리팩토링_as_is_to_be.md`
  - 리팩토링 변경 추적 문서

## 2026-04-06 16:06

### 변경 파일
- `t2sql_raw/MD/t2s/retriever_tool.py`
- `t2sql_raw/MD/t2s/topic_decision_graph.py`
- `t2sql_raw/MD/t2s/state_types.py`
- `t2sql_raw/MD/edit_log.md`

### 변경 내용: `select_table` 기반 glossary 표준/코드 테이블 필터 추가

**변경 구체 사유**
- `table_router`가 먼저 선택한 테이블 물리명(`select_table[0]`)이 있음에도 glossary 표준/코드 검색은 `topic`까지만 좁혀져 다른 테이블 문서가 함께 검색될 수 있었음
- 유저 요구사항상 `select_table`이 비어 있으면 glossary가 진행되면 안 되므로, glossary 진입 시점의 명시적 검증이 필요했음
- `select_table` 런타임 값은 리스트인데 상태 타입이 문자열로 선언돼 있어 코드 이해와 유지보수에 혼선을 줄 수 있었음

**구체 변경 내용**
- `retriever_tool.py`
  - glossary 필터 생성 함수에 `table_phys_nm` 인자를 추가
  - vector/BM25 glossary 검색 모두 `document_type + topic + tbl_phys_nm` 필터를 사용할 수 있도록 전달 체인 확장
  - 비즈 tool은 그대로 두고, 표준용어/코드값 tool만 선택 테이블 물리명을 캡처하도록 변경
- `topic_decision_graph.py`
  - `select_table[0]` 추출 helper 추가
  - `select_table`이 비어 있으면 glossary를 실행하지 않고 예외로 중단하도록 방어 로직 추가
  - glossary tool 생성 시 `topic`과 선택 테이블을 함께 전달
- `state_types.py`
  - `select_table` 타입을 `NotRequired[List[str]]`로 정리

**영향 받는 파일 및 로직**
- `t2sql_raw/MD/t2s/retriever_tool.py`
  - glossary OpenSearch 필터 조합
  - glossary tool 생성 로직
- `t2sql_raw/MD/t2s/topic_decision_graph.py`
  - glossary node 상태 검증
  - table_router 이후 선택 테이블 전달
- `t2sql_raw/MD/t2s/state_types.py`
  - LangGraph state 타입 힌트

## 2026-04-06 15:20

### 변경 파일
- `glue_query/glue_query_0403.py`
- `t2sql_tool/t2s/retriever.py`
- `t2sql_tool/tests/test_retriever_glossary.py`
- `t2sql_raw/MD/edit_log.md`

### 변경 내용: glossary 적재 upper 정규화 및 `tbl_phys_nm` 확장 반영

**변경/구축 사유**
- `word_phys_nm`와 schema `col_phys_nm` 비교 규칙이 일관되지 않아 적재 시 대소문자 mismatch 위험이 있었음.
- 표준 용어/표준 코드 문서에 `tbl_phys_nm`가 없어 물리 테이블 기준 검색/출력 정보가 누락되고 있었음.
- `tbl_phys_nm` 추가 시 code name fallback 로직이 잘못된 값을 코드명으로 읽지 않도록 소비부도 함께 보강할 필요가 있었음.

**구축 내용**
- `glue_query_0403.py`
  - `as_uppercase_string()` helper 추가
  - `word_phys_nm` uppercase 정규화
  - schema `tbl_phys_nm` uppercase 정규화
  - schema lookup SQL을 `UPPER(col_phys_nm)` 기준 비교로 보정
  - 표준 용어/표준 코드 metadata에 `tbl_phys_nm` 추가
  - 표준 용어/표준 코드 `search_text`/`content`에 `tbl_phys_nm` 반영
  - 코드명 컬럼을 찾은 경우에만 code name 값을 uppercase 저장
- `t2sql_tool/t2s/retriever.py`
  - reserved metadata key에 `tbl_phys_nm` 추가
  - normalized glossary metadata에 `tbl_phys_nm` 추가
  - glossary 출력에 `테이블물리명(tbl_phys_nm)` 추가
- `t2sql_tool/tests/test_retriever_glossary.py`
  - `tbl_phys_nm` 출력 및 순서 검증 추가
  - `tbl_phys_nm`가 code name fallback으로 오염되지 않는 테스트 추가

**영향 받는 파일 및 로직**
- `glue_query/glue_query_0403.py`
  - source row normalize
  - schema lookup SQL
  - standard term/code metadata build
- `t2sql_tool/t2s/retriever.py`
  - glossary normalize metadata
  - glossary item format
  - code name fallback
- `t2sql_tool/tests/test_retriever_glossary.py`
  - glossary formatter 회귀 테스트

**검증 메모**
- `python -m py_compile` 통과
- `python -m unittest tests.test_retriever_glossary`는 현재 환경에 `langchain_core`가 없어 import 단계에서 실패

## 2026-04-06 13:31

### 변경 파일
- `t2sql_raw/MD/upper_적용_판단_체크리스트.md`
- `t2sql_raw/MD/edit_log.md`

### 변경 내용: `upper()` 적용 판단 체크리스트 문서 신설

**변경/구축 사유**
- OpenSearch 필터링과 Glue 적재 기준을 함께 볼 때, 영문 대소문자 정규화는 전역 처리보다 식별자 필드 선별 적용이 더 안전하다는 판단 기준을 문서로 고정할 필요가 있었음.
- `retriever_tool.py`, `retriever.py`, `glue_query_0403.py`에 흩어진 exact match 지점을 후속 작업 전에 한 번에 참조할 수 있도록 정리할 필요가 있었음.

**구축 내용**
- `upper()` 적용 원칙을 phase 단위로 정리한 MD 문서를 신규 작성함.
- exact match 기반 판단 체크리스트와 비적용 권장 필드를 구분해 기록함.
- 문서 하단에 현재 코드 기준 `upper()` 적용 후보 필드만 별도 칼럼으로 정리함.

**영향 받는 파일 및 로직**
- `t2sql_raw/MD/upper_적용_판단_체크리스트.md`
- `t2sql_raw/MD/t2s/retriever_tool.py`
  - glossary filter의 `.keyword` / `match_phrase` 혼합 비교 판단 기준 문서화
- `t2sql_raw/MD/t2s/retriever.py`
  - schema filter exact match 판단 기준 문서화
- `glue_query/glue_query_0403.py`
  - `word_phys_nm`, `col_phys_nm`, `table_id` 식별자 정규화 후보 기준 문서화

**비고**
- 이번 변경은 문서 및 로그 적재만 포함하며 런타임 코드 로직은 수정하지 않음.

## 2026-04-02 21:02

### 변경 파일
- `t2sql_raw/agent.py`

### 변경 내용: `response_node` 추가 (guardrail NO / topic END 응답 미반환 문제 수정)

**문제**
`guardrail_router`가 `"NO"` 반환 시, `topic_router`가 `"END"` 반환 시 바로 LangGraph `END`로 종료되어 `state["response"]`가 한 번도 set되지 않은 채 `main_chat.py`의 `response['response']`가 빈 문자열로 반환되는 문제.

**해결**
- `response_node` 함수 추가 (graph_builder 선언 직전 위치)
- `add_node("response_node", response_node)` 등록
- `"NO": "END"` → `"NO": "response_node"` 변경
- `"END": "END"` → `"END": "response_node"` 변경
- `add_edge("response_node", END)` 추가

**변경 줄 수**: 추가 5줄, 수정 2줄 (agent.py 외 파일 무변경)
