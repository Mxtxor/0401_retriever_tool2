# glossary `select_table` 리팩토링 as-is / to-be 비교

## 1. 문서 목적
- `table_router` 이후 확정된 `select_table[0]`가 glossary 표준/코드 검색에 어떻게 반영되도록 바뀌었는지 정리한다.
- 어느 폴더의 어느 파일을 수정했는지와, 수정 전/후 동작 차이를 한 번에 파악할 수 있게 한다.

## 2. 변경된 폴더와 파일

### 폴더
- `0401_retriever_tool2/0403_retriever_tool/t2sql_raw/MD/t2s`

### 수정 파일
- `retriever_tool.py`
- `topic_decision_graph.py`
- `state_types.py`

### 신규 문서
- `glossary_select_table_리팩토링_as_is_to_be.md`

## 3. 전체 흐름 비교

### as-is
1. `table_router`가 사용자 입력 번호를 실제 테이블명 리스트(`select_table`)로 변환한다.
2. `glossary` 노드는 `topic`만 읽어서 glossary tool을 만든다.
3. 표준용어/코드 검색은 `document_type`, `topic`까지만 필터링한다.
4. 선택한 테이블과 무관한 glossary 문서도 함께 검색될 수 있다.

### to-be
1. `table_router`가 확정한 `select_table[0]`를 `glossary`가 필수 입력으로 읽는다.
2. `select_table`이 비어 있으면 glossary는 실행되지 않는다.
3. 비즈 glossary tool은 기존과 동일하게 유지한다.
4. 표준용어/코드 glossary tool은 `document_type + topic + metadata.tbl_phys_nm` 조건으로만 검색한다.
5. 사용자가 고른 테이블과 동일한 `tbl_phys_nm`를 가진 glossary 문서만 수집된다.

## 4. 파일별 as-is / to-be

### 4.1 `t2sql_raw/MD/t2s/retriever_tool.py`

#### 역할
- glossary OpenSearch 필터를 만들고, runtime glossary tool을 생성하는 파일

#### as-is
- `_build_glossary_group_filter()`는 `document_type`, `subject_area`만 받는다.
- `build_glossary_tools_for_topic(topic)`는 `topic`만 받아 tool을 생성한다.
- 표준용어/코드 tool도 선택 테이블 값을 전혀 모른다.

#### to-be
- `_build_glossary_group_filter()`가 `table_phys_nm`까지 받아 `metadata.tbl_phys_nm` 필터를 추가한다.
- `_collect_glossary_group_docs()`, `_render_glossary_groups()`, `_run_glossary_group_tool()`, `_create_glossary_group_tool()`까지 동일 값을 전달한다.
- `build_glossary_tools_for_topic(topic, selected_table)`로 확장된다.
- 비즈 tool은 기존 동작을 유지한다.
- 표준용어/코드 tool만 `selected_table`을 캡처해 테이블 기준 검색을 수행한다.

#### 핵심 코드 변화
```python
# as-is
def _build_glossary_group_filter(document_type, subject_area=None):
    ...

def build_glossary_tools_for_topic(topic: str) -> List:
    ...
```

```python
# to-be
def _build_glossary_group_filter(
    document_type,
    subject_area=None,
    table_phys_nm: Optional[str] = None,
):
    ...

def build_glossary_tools_for_topic(
    topic: str,
    selected_table: Optional[str] = None,
) -> List:
    ...
```

### 4.2 `t2sql_raw/MD/t2s/topic_decision_graph.py`

#### 역할
- `table_router` 이후 `glossary` 노드에서 실제 agent를 실행하는 파일

#### as-is
- `glossary()`는 `state["topic_info"]["topic"]`만 읽는다.
- `select_table`이 state에 있어도 glossary tool 생성에는 전달되지 않는다.
- `select_table`이 비정상이어도 glossary 실행 전 검증이 없다.

#### to-be
- `_get_selected_table()` helper가 `state["select_table"][0]`를 추출한다.
- `select_table`이 비어 있거나 첫 값이 비어 있으면 `ValueError`로 glossary를 중단한다.
- `glossary()`는 `build_glossary_tools_for_topic(topic, selected_table)`로 tool을 생성한다.

#### 핵심 코드 변화
```python
# as-is
async def glossary(state: State):
    topic = state["topic_info"]["topic"]
    glossary_tools = build_glossary_tools_for_topic(topic)
```

```python
# to-be
def _get_selected_table(state: State) -> str:
    ...

async def glossary(state: State):
    topic = state["topic_info"]["topic"]
    selected_table = _get_selected_table(state)
    glossary_tools = build_glossary_tools_for_topic(topic, selected_table)
```

### 4.3 `t2sql_raw/MD/t2s/state_types.py`

#### 역할
- LangGraph state 타입 정의 파일

#### as-is
- `select_table` 타입이 `str`로 선언돼 있다.
- 실제 runtime JSON 구조(`["RM_..."]`)와 타입 선언이 맞지 않는다.

#### to-be
- `select_table` 타입을 `NotRequired[List[str]]`로 변경한다.
- 실제 `table_router` 출력 구조와 타입 힌트가 일치한다.

#### 핵심 코드 변화
```python
# as-is
select_table: str
```

```python
# to-be
select_table: NotRequired[List[str]]
```

## 5. 이번 수정에서 의도적으로 건드리지 않은 부분
- `agent.py`의 graph edge 순서는 이미 `table_router -> glossary`로 맞아 있어서 수정하지 않았다.
- `glossary_biz_retriever_tool`은 테이블 필터를 걸지 않았다.
- 다중 선택 테이블 로직은 추가하지 않고 첫 번째 선택값만 사용한다.
- `select_table`이 비어 있을 때 topic-only fallback은 추가하지 않았다.

## 6. 기대 효과
- 표준용어/코드 glossary 검색에서 선택한 테이블과 무관한 문서 유입이 줄어든다.
- `select_table` 비정상 상태를 glossary 진입 시점에서 바로 차단할 수 있다.
- 주니어 개발자도 수정 위치와 전후 차이를 파일 기준으로 빠르게 이해할 수 있다.
