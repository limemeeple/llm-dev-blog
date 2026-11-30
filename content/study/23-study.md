---
title: "23. RAG 3"
date: 2026-10-08
draft: false
tags: ["rag", "langgraph", "routing"]
categories: ["STUDY"]
summary: "이어드림2026 서비스 개발 수업 정리"
weight: 23
---
### 질문 라우팅이란?
지금까지는 질문이 오면 무조건 VectorDB를 검색했다(21, 22번). 하지만 "안녕?" 같은 질문에는 검색이 필요 없고, 표 데이터에 대한 질문은 PDF보다 엑셀을 보는 것이 정확하다.

그래서 LLM이 먼저 질문을 보고 **어떤 방법으로 답할지 고른 뒤** 해당 노드로 보낸다. 분기는 20번에서 배운 'add_conditional_edges'를 그대로 사용한다.

|route|조건|참고 데이터|
|---|---|---|
|plain|어디에도 속하지 않는 일반 질문|없음 (모델이 아는 내용)|
|excel|인공지능 학습용 데이터 관련|CSV (pandas)|
|vector|인공지능 산업 동향 관련|PDF → ChromaDB|

```
                     ┌─ plain  → [plain_answer] ──────────────────┐
START → [init_answer]├─ excel  → [excel_data] → [excel_answer] ───├→ END
                     └─ vector → [vector_db] ─────────────────────┘
```

----------------------
### 데이터 준비
#### [06_answer_route > store_func.py]
```
data_dir = 'data'

embed_fn = OllamaEmbeddings(model='nomic-embed-text:latest')
client = chromadb.PersistentClient(path='store')
coll = Chroma(client=client,collection_name='rag_data', embedding_function=embed_fn)

# PDF 를 읽어서 잘게 쪼갠 뒤 VectorDB 에 저장 (최초 1회만 실행)
def insert_data():
    reader = PdfReader(f'{data_dir}/2023년 국내외 인공지능 산업 동향 연구.pdf')
    text = ''
    for page in reader.pages:
        text += page.extract_text()

    text_splitter = RecursiveCharacterTextSplitter(chunk_size=150, chunk_overlap=30, length_function=len)
    docs = [Document(page_content=chunk) for chunk in text_splitter.split_text(text)]
    coll.add_documents(docs)

# 엑셀(CSV) 데이터는 DataFrame 으로 불러온다.
def load_excel_data():
    file_name = '한국지능정보사회진흥원_인공지능 학습용 데이터 구축 현황_20210104.csv'
    return pandas.read_csv(f'{data_dir}/{file_name}',index_col=0)
```
- PDF 저장 방법은 21번과 같다.

----------------------
### State와 라우팅 노드
#### [06_answer_route > node_func.py]
```
class State(TypedDict):
    question:str        # 질문
    generation:str      # 생성된 답 (init_answer 에서는 route 값을 잠시 담는다)
    data:str            # 참고한 데이터
    code:str            # 요청시 생성된 코드
    context:List[Any]   # 대화내용 저장 (07 에서 사용)

def get_state():
    return StateGraph(State)

# format='json' : 모델이 반드시 JSON 형태로만 답하게 한다.
route_llm = ChatOllama(model="gemma4:e4b", format='json')
llm = ChatOllama(model="gemma4:e4b")

def init_answer(state:State):
    """질문을 보고 plain, excel, vector 중 하나를 고르는 노드"""
    question = state['question']
    sys_prompt = """
    당신은 사용자의 질문을 통해 RAG, 엑셀데이터 중 어느것을 활용할지 결정하는 전문가 입니다.
    'excel': 인공지능 데이터와 관련일 경우 선택
    'vector': 인공지능 산업 동향 관련일 경우 선택
    'plain': 위 두 경우 어디에도 속하지 않을경우 선택
    [출력규칙]
    json 형태로 'route' 라는 키에 대한 답으로 작성할것
    예) {{"route":"plain"}}
    """
    # 템플릿 안에서 { } 를 글자로 쓰려면 {{ }} 로 써야 한다.
    route_prompt = ChatPromptTemplate.from_messages([('system',sys_prompt),('human','{question}')])
    # JsonOutputParser : JSON 문자열 -> dict
    chain = route_prompt|route_llm|JsonOutputParser()
    result = chain.invoke({'question':question})   # {'route': 'vector'}
    return {'question':question, 'generation':result['route']}

# 라우터 함수 : 노드가 아니라 어디로 갈지 '문자열'만 반환한다.
def router(state:State):
    return state['generation']   # plain, excel, vector
```

----------------------
### 답변 노드
#### [06_answer_route > node_func.py] - plain
```
def plain_answer(state:State):
    """검색 없이 모델이 학습한 내용으로 답변"""
    question = state['question']
    answer = llm.invoke(question)
    return {'question':question, 'generation':answer.content}
```
#### [06_answer_route > node_func.py] - excel
엑셀은 VectorDB처럼 검색하지 않는다. LLM에게 **pandas 코드를 짜게 하고**, 그 코드를 실행한 결과로 답한다.
```
def excel_data(state:State):
    """질문에 답할 수 있는 pandas 코드를 만들고 실행하는 노드"""
    question = state['question']
    df = load_excel_data()
    sys_prompt = f"""
    당신은 주어진 데이터를 분석하는 데이터 분석가 입니다.
    주어진 DataFrame 으로 질문에 답할수 있는 정보를 출력하는 파이썬 코드를 작성하세요
    DataFrame 이름은 excel_df 이며, 다음과 같은 컬럼들이 있습니다.
    컬럼들 : {df.columns}
    데이터는 이미 로드되어 있으므로 데이터 로드 코드는 생략하세요.
    """
    prompt = ChatPromptTemplate.from_messages([('system',sys_prompt),('human','{question}')])

    # 답변 -> 문자열 -> 코드 부분만 추출
    chain = prompt|llm|StrOutputParser()|python_code_parser
    code = chain.invoke({'question':question})
    data = run_code('excel_df',df,code)   # 코드 실행 결과(print 된 내용)
    return {'question':question, 'generation':code, 'code':code, 'data':data}

def excel_answer(state:State):
    """코드 실행 결과를 바탕으로 사람이 읽을 답변을 만드는 노드"""
    msg_list = [
        ('system',"사용자가 입력한 질문을 제공된 데이터를 바탕으로 답하세요"),
        ('human','질문:{question}\n데이터:{context}')
    ]
    chain = ChatPromptTemplate.from_messages(msg_list)|llm|StrOutputParser()
    state['generation'] = chain.invoke({'question':state['question'],'context':state['data']})
    return state
```
#### [06_answer_route > utils.py]
```
def python_code_parser(text:str):
    """답변 중에서 ```python 으로 감싸진 코드만 꺼낸다."""
    # ```python -> ``` -> [설명, code내용, 설명]
    code_list = text.replace("```python","```").strip().split("```")
    if len(code_list) == 1:   # ``` 이 없으면 그대로 코드로 본다.
        return code_list[0]
    return code_list[1]

def run_code(df_name,df,input_code:str):
    """코드를 실행하고, print 된 내용을 문자열로 돌려준다."""
    output = io.StringIO()   # 문자열을 담는 임시 저장소
    try:
        # with 안에서 print 되는 내용은 화면 대신 output 으로 간다.
        with contextlib.redirect_stdout(output):
            # exec(코드, 코드에서 쓸 변수) -> 코드 안에서 excel_df 를 쓸 수 있다.
            exec(input_code,{df_name:df})
    except Exception as e:
        print(f'Error : {e}',file=output)
    return output.getvalue()
```
- 'exec'는 LLM이 만든 코드를 그대로 실행하므로 실습용이다. 실제 서비스에서는 위험하다.

#### [06_answer_route > node_func.py] - vector
```
def vector_db(state:State):
    """VectorDB 검색 결과를 참고해서 답변 (21번의 RAG)"""
    question = state['question']
    ret = coll.as_retriever(search_kwargs={"k":5})   # 상위 5개 검색
    data = (ret|retrieve_to_text).invoke(question)   # 문서들 -> 하나의 문자열
    msg_list = [
        ("system","사용자의 질문을 제공하는 정보를 바탕으로 대답하세요"),
        ("human", "질문:{question}\n정보:{context}")
    ]
    chain = ChatPromptTemplate.from_messages(msg_list)|llm|StrOutputParser()
    answer = chain.invoke({'context':data,'question':question})
    return {'question':question, 'generation':answer, 'data':data}
```

----------------------
### 그래프 조립
#### [06_answer_route > main.py]
```
wf = get_state()

wf.add_node('init_answer',init_answer)    # 질문 분류
wf.add_node('plain_answer',plain_answer)  # 일반답변
wf.add_node('excel_data',excel_data)      # 엑셀 코드 생성/실행
wf.add_node('excel_answer',excel_answer)  # 엑셀 결과로 답변
wf.add_node('vector_db',vector_db)        # RAG 답변

wf.set_entry_point('init_answer')
# router 가 반환한 문자열 -> 이동할 노드
wf.add_conditional_edges('init_answer', router,
    {
        'plain':'plain_answer',
        'excel':'excel_data',
        'vector':'vector_db'
    })

wf.add_edge('plain_answer',END)
wf.add_edge('excel_data','excel_answer')
wf.add_edge('excel_answer',END)
wf.add_edge('vector_db',END)

app = wf.compile()
result = app.invoke({'question':input('질문을 입력하세요.')})
print(result['generation'])
```
- 원본에는 'router'도 노드로 등록되어 있지만, 실제로는 조건 함수로만 쓰이고 연결된 엣지가 없다.

----------------------
### 대화 기억하기 (07_history)
06은 한 번 묻고 끝난다. 07은 18번에서 했던 history를 LangGraph의 **MemorySaver**로 저장해서 이어서 대화한다. 06과 같은 부분은 생략하고 바뀐 부분만 본다.

```
[init_answer] → (plain / excel / vector) → [end_point] → END
                                               │
                                  context 에 질문, 답변 저장
                                  (MemorySaver 가 thread_id 별로 보관)
```
#### [07_history > node_func.py] - 대화 저장 노드 (추가)
```
from langchain_core.messages import AIMessage, HumanMessage

# 모든 답변 노드가 마지막에 거쳐가는 노드
def end_point_answer(state:State):
    context = state.get('context',[])   # 처음에는 context 가 없으므로 기본값 []
    context.append(HumanMessage(content=state['question']))
    context.append(AIMessage(content=state['generation']))
    state['context'] = context
    print(f"대화 히스토리 갯수 : {len(state['context'])}")
    return state
```
#### [07_history > node_func.py] - 답변 노드에 history 넣기
```
def plain_answer(state:State):
    question = state['question']
    msg_list = []
    context = state.get('context',[])
    if len(context) > 0:
        # append([4,5,6]) -> [1,2,3,[4,5,6]]
        # extend([4,5,6]) -> [1,2,3,4,5,6]  (메시지를 하나씩 펼쳐서 넣는다)
        msg_list.extend(context)
    msg_list.append(HumanMessage(content=question))
    chain = ChatPromptTemplate.from_messages(msg_list)|llm|StrOutputParser()
    answer = chain.invoke({})   # 변수가 없으므로 빈 dict
    return {'question':question,'generation':answer}

def vector_db(state:State):
    ...
    msg_list = []
    msg_list.extend(state.get('context',[]))   # 지난 대화를 먼저 넣고
    msg_list.append(("system","사용자의 질문을 제공하는 정보를 바탕으로 대답하세요"))
    msg_list.append(("human", "질문:{question}\n정보:{data}"))
    chain = ChatPromptTemplate.from_messages(msg_list)|llm|StrOutputParser()
    answer = chain.invoke({'question':question,'data':data})
    return {'question':question, 'generation':answer, 'data':data}
```
- excel_answer도 vector_db와 같은 방식으로 context를 앞에 넣는다.
- 원본은 'f"질문:{question}\n정보:{data}"'처럼 f-string으로 값을 미리 넣었다. 검색 결과나 코드 실행 결과에 '{ }'가 있으면 템플릿 변수로 읽혀서 에러가 나기 때문에 '{data}' 자리로 남기고 invoke에서 넘기도록 고쳤다.

#### [07_history > main.py] - 바뀐 부분
```
import uuid
from langgraph.checkpoint.memory import MemorySaver

wf.add_node('end_point',end_point_answer)

# 답변 노드 -> END 대신 end_point 로
wf.add_edge('plain_answer','end_point')
wf.add_edge('excel_answer','end_point')
wf.add_edge('vector_db','end_point')
wf.add_edge('end_point',END)

# checkpointer 를 주면 실행이 끝난 뒤의 state 가 thread_id 별로 저장된다.
app = wf.compile(checkpointer=MemorySaver())
config = {'configurable':{'thread_id': uuid.uuid4()}}

while True:
    query = input('질문을 입력하세요.(종료는 exit)\n')
    if query == 'exit':
        break
    # 같은 config 로 실행 -> 저장된 context 를 이어받는다.
    result = app.invoke({'question':query},config)
    print(result['generation'])

# 저장된 대화 확인
for ctx in app.get_state(config).values['context']:
    print(ctx)
```
| |06_answer_route|07_history|
|---|---|---|
|compile|compile()|compile(checkpointer=MemorySaver())|
|실행|한 번 묻고 종료|exit 전까지 반복|
|이전 대화|모름|context 로 전달|
|마지막 노드|각 답변 노드 → END|end_point → END|

- 20번에서는 MemorySaver를 '멈췄다가 이어서 실행'하는 데 썼고, 여기서는 '실행이 끝난 state를 다음 질문에서 이어받는' 데 쓴다.
- invoke에 'question'만 넘겨도 저장된 'context'는 그대로 남아 있다. 넘긴 키만 덮어쓰기 때문이다.
- 18번과 달리 thread_id로 대화를 구분하므로 사용자별로 history를 따로 둘 수 있다.
