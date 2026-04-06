## Schema Tool Refactor Plan

### Summary
- 범위는 `[t2sql_raw](/e:/PROJECT/SK인텔릭스/0406/0401_retriever_tool2/0403_retriever_tool/t2sql_raw)` 내부만으로 제한한다.
- 목표는 `SchemaIngester.relevant_schema()`를 유지한 채, 이를 LangChain tool로 감싸서 `react agentic`하게 호출하도록 바꾸는 것이다.
- 최소 수정 원칙을 따른다. 그래프 토폴로지와 glossary 노드 구조는 유지하고, schema agent는 SQL 생성 단계 안에서만 도입한다.

### Key Changes
- [retriever_tool.py](/e:/PROJECT/SK인텔릭스/0406/0401_retriever_tool2/0403_retriever_tool/t2sql_raw/MD/t2s/retriever_tool.py)에 `build_schema_tools_for_context(topic, selected_table)`를 추가한다.
- 위 builder는 `schema_retriever_tool` 1개만 반환한다. tool 시그니처는 `query: str, top_k: int = 99, weight_vector: float = 0.7`로 고정하고, `topic`과 `selected_table`은 closure로 바인딩한다.
- schema tool 내부 구현은 새로운 검색 로직을 만들지 않고 기존 `SchemaIngester.relevant_schema()`를 그대로 호출한다. 즉, 이번 작업은 “retrieval 재구현”이 아니라 “tool wrapping + agent orchestration”으로 한정한다.
- [prompt.py](/e:/PROJECT/SK인텔릭스/0406/0401_retriever_tool2/0403_retriever_tool/t2sql_raw/MD/t2s/prompt.py)에 `PROMPT_SCHEMA_REACT`를 추가한다.
- `PROMPT_SCHEMA_REACT`는 다음 정책으로 고정한다: 첫 호출은 원문 질문으로 tool 호출, 결과가 부족할 때만 최대 1회 재호출, 같은 query 반복 금지, 최종 출력은 SQL 프롬프트에 바로 넣을 수 있는 schema context 문자열만 반환, JSON 출력은 하지 않는다.
- [text2sql_graph.py](/e:/PROJECT/SK인텔릭스/0406/0401_retriever_tool2/0403_retriever_tool/t2sql_raw/MD/t2s/text2sql_graph.py)에서 direct call `client.relevant_schema(...)`를 제거하고, schema agent 호출 결과를 `relevant_messages`로 사용하도록 바꾼다.
- `fewshot` retrieval과 `glossary_result` 주입 방식은 그대로 유지한다. 즉 SQL 생성 프롬프트의 나머지 입력 계약은 바꾸지 않는다.
- schema agent의 최종 텍스트 추출은 glossary에서 쓰는 방식과 동일하게 “마지막 non-tool AI 메시지”만 읽도록 한다. 다만 이번 리팩토링에서는 공용 유틸 분리 없이 `text2sql_graph.py` 내부 private helper로만 처리한다.
- [retriever.py](/e:/PROJECT/SK인텔릭스/0406/0401_retriever_tool2/0403_retriever_tool/t2sql_raw/MD/t2s/retriever.py)의 `relevant_schema()`는 현재 선택 테이블 계약에 맞게 필터를 보정한다. topic 필터는 유지하고, table 필터는 `tbl_lgcl_nm`와 `tbl_phys_nm` 둘 다 매칭되도록 broaden한다.
- glossary 노드에는 schema tool을 넣지 않는다. 현재 구조대로 glossary는 glossary tool만 담당하게 둔다.
- `glossary_json["rewritten_query"]`는 이번 작업에서 전파하지 않는다. schema agent 입력은 계속 `state["question"]`를 사용한다.

### Test Plan
- schema tool builder가 tool 1개만 반환하고, 이름이 `schema_retriever_tool`인지 확인한다.
- schema tool이 바인딩된 `topic`/`selected_table`과 기본 파라미터를 사용해 `relevant_schema()`로 위임되는지 확인한다.
- schema agent 호출 후 메시지 목록에 tool call이 생성되고, 최종 non-tool AI 메시지에서 schema context 문자열이 정상 추출되는지 확인한다.
- 기존 실행 흐름인 `table_router -> glossary -> prev_router -> sql_generate`가 그래프 변경 없이 그대로 유지되는지 확인한다.
- SQL 프롬프트 입력에서 `relevant_messages`만 schema agent 결과로 바뀌고, `glossary_result`와 `relevant_fewshot`은 기존과 동일하게 전달되는지 확인한다.
- `selected_table`가 물리명이어도 schema retrieval이 비지 않는지 확인한다.
- schema 결과가 비어도 예외 없이 빈 문자열 또는 짧은 fallback 문자열로 SQL 단계가 진행되는지 확인한다.
- `topic` 또는 `select_table[0]`가 비어 있으면 agent 실행 전에 명시적인 `ValueError`를 내도록 확인한다.

### Assumptions
- 이번 작업은 “schema tool화 + schema agent 도입”까지만 한다. glossary node 확장, state 추가, router 로직 변경은 하지 않는다.
- `SchemaIngester.relevant_schema()`는 계속 단일 source of truth로 유지한다.
- `rewritten_query`의 실제 누적 전파는 후속 과제로 분리한다.
- 자동화 테스트 신규 구축은 범위 밖으로 두고, 우선은 단위 수준 검증과 1건 이상의 실행 경로 검증으로 마무리한다.
