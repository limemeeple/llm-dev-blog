---
title: "20. LangGraph & Cloud"
date: 2026-09-20
draft: false
tags: ["langgraph", "aws", "ec2"]
categories: ["STUDY"]
summary: "이어드림2026 서비스 개발 수업 정리"
weight: 20
---
## LangGraph
### LangGraph란?
LangChain의 체인은 'A → B → C'처럼 한 방향으로만 흐른다.

LangGraph는 작업을 **노드(Node)**로 만들고 **엣지(Edge)**로 연결해서 분기, 반복, 사람 승인 같은 흐름을 그래프로 만들 수 있다.
|용어|의미|
|---|---|
|State|노드끼리 주고받는 공용 저장소 (class)|
|Node|실제 일을 하는 함수|
|Edge|노드 → 노드 연결 (순서)|
|Conditional Edge|조건에 따라 다른 노드로 보내는 연결|
|compile()|설계한 그래프를 실행 가능한 앱으로 만듦|

----------------------
### 기본 구조
#### [01_basic.py]
```
from langchain_ollama import ChatOllama
from langgraph.constants import END
from langgraph.graph import StateGraph
from pydantic import BaseModel

# 1. 상태 저장소 - 노드들이 같이 읽고 쓰는 공간
class SimpleState(BaseModel):
    ori_query:str = ''
    refined_query:str = ''
    response:str = ''

llm = ChatOllama(model="gemma4:e4b", temperature=0.3)

# 2. 노드 준비 - state 를 받아서 수정한 뒤 다시 반환한다.
def refined_text_node(state:SimpleState) -> SimpleState:
    """유저의 문장을 정중하고 명확하게 다듬는 노드"""
    prompt = f"""
    다음의 [문장]을 정중하고 명확한 형태로 다듬어줘
    오직 다듬어진 문장을 한개만 보여줘
    [문장]
    {state.ori_query}
    """
    res = llm.invoke(prompt)
    state.refined_query = res.content.strip()
    return state

def call_llm_node(state:SimpleState) -> SimpleState:
    """다듬어진 문장을 바탕으로 답변을 생성하는 노드"""
    res = llm.invoke(state.refined_query)
    state.response = res.content.strip()
    return state

# 3. 노드 조립
work_flow = StateGraph(SimpleState)               # 저장소 등록
work_flow.add_node("refiner",refined_text_node)   # 노드 이름, 실행할 함수
work_flow.add_node("generator",call_llm_node)

work_flow.set_entry_point("refiner")              # 시작점
work_flow.add_edge("refiner","generator")         # refiner -> generator
work_flow.add_edge("generator",END)               # generator -> END

# 4. 컴파일 및 실행
app = work_flow.compile()
result = app.invoke({"ori_query":"밥 줘"})
print(result['refined_query'], result['response'])
```
```
START → [refiner] → [generator] → END
```
#### 단계별로 보기 (stream)
```
# stream_mode="updates" : 노드 하나가 끝날 때마다 {노드이름: 바뀐 값} 을 준다.
for node in app.stream({"ori_query":query},stream_mode="updates"):
    for name,val in node.items():
        print(f"{name}:{val}")
```

----------------------
### 조건 분기 (Conditional Edge)
고객 문의를 분석해서 결제 부서 / 기술 부서로 나눠 보낸다.
#### [03_condition_edge.py]
```
class SupportState(BaseModel):
    query:str=""
    dept:str=""
    response:str=""

llm = ChatOllama(model="gemma4:e4b", temperature=0) # 분류 작업이라 0

def analyzer_node(state:SupportState) -> SupportState:
    """고객의 문의를 받아서 어느 부서 문의인지 분류해주는 노드"""
    prompt = f"""
    [고객문의] 를 분석하여 'billing' 또는 'technical' 중 하나로만 대답하세요.
    [분류 기준]
    - billing : 결제, 환불, 요금제, 구독, 영수증, 가격 관련 문의
    - technical : 앱 오류, 로그인 실패, 화면 멈춤, 네트워크 문제 등의 시스템 장애 관련 문의
    [고객문의]
    {state.query}
    """
    dept = llm.invoke(prompt).content.strip().lower()
    # 모델이 'Billing.' 처럼 대답할 수도 있어서 포함 여부로 확인
    state.dept = "billing" if 'billing' in dept else "technical"
    return state

def billing_node(state:SupportState) -> SupportState:
    state.response = "결제 및 환불 관련 안내 : 마이페이지 > 결제내역에서 신청하세요"
    return state

def technical_node(state:SupportState) -> SupportState:
    state.response = "기술지원 안내 : 이용에 불편을 드려서 죄송합니다. 곧 복구하도록 하겠습니다."
    return state

# 라우터 함수 : 노드가 아니다. 어디로 갈지 '문자열'만 반환한다.
def route_by_dept(state:SupportState) -> str:
    return "go_to_tech" if state.dept == "technical" else "go_to_bill"

wf = StateGraph(SupportState)
wf.add_node("analyzer",analyzer_node)
wf.add_node("billing",billing_node)
wf.add_node("tech",technical_node)

wf.set_entry_point("analyzer")
# 시작노드, 분기함수, {분기함수 반환값 : 갈 노드}
wf.add_conditional_edges(
    "analyzer",
    route_by_dept,
    {
        "go_to_bill":"billing",
        "go_to_tech":"tech"
    })
wf.add_edge("billing",END)
wf.add_edge("tech",END)
app = wf.compile()
```
```
                 ┌─ go_to_bill → [billing] ─┐
START → [analyzer]                          ├→ END
                 └─ go_to_tech → [tech] ────┘
```

----------------------
### 반복 (Loop)
카피라이터가 쓰고, 검수자가 평가해서 통과 못 하면 다시 쓰게 한다.
#### [04_loop.py]
```
class WriteState(BaseModel):
    topic:str=''    # 글의 주제
    draft:str=''    # 작성된 초안
    feedback:str='' # 피드백내용
    state:str=''    # 통과(PASS), 재시도(RETRY)
    count:int=0     # 시도 횟수(일정 횟수를 넘으면 중지하려고)

def write_node(state:WriteState) -> WriteState:
    """카피를 최초 또는 피드백에 의거 재작성 하는 노드"""
    if not state.draft: # draft 가 없으면 최초작성
        prompt = f"[주제] 에 대해서 한문장으로 된 멋진 광고카피를 작성하세요. [주제] : {state.topic}"
    else:               # 있으면 피드백 반영해서 수정
        prompt = f"[피드백]을 반영하여 [광고카피]를 수정해 주세요. [피드백] : {state.feedback} [광고카피] : {state.draft}"
    state.count += 1
    state.draft = llm.invoke(prompt).content.strip()
    return state

def critic_node(state:WriteState) -> WriteState:
    """카피를 검증하고 승인여부와 피드백을 반환하는 노드"""
    prompt = f"""
        다음의 [광고카피]를 평가해 주세요.
        [광고카피] : {state.draft}
        [합격조건] 카피 내 '혁신' 또는 '미래' 라는 키워드가 반드시 포함되어야 함
        [출력조건] 아래 형태의 JSON 포맷으로만 응답
        {{
        "state":"오직 PASS 또는 RETRY 만 표기",
        "feedback":"RETRY 일 경우 이유, PASS 일 경우 칭찬"
        }}
    """
    # f-string 안에서 { } 를 글자로 쓰려면 {{ }} 로 두 번 써야 한다.
    result = json.loads(llm.invoke(prompt).content.strip()) # 문자열 -> dict
    state.state = result['state']
    state.feedback = result['feedback']
    return state

def route_by_review(state:WriteState) -> str:
    if state.state == 'PASS':
        return "go_end"
    elif state.count >= 3:   # 무한 반복을 막는 안전장치
        return "go_end"
    else:
        return "go_retry"

wf = StateGraph(WriteState)
wf.add_node('writer',write_node)
wf.add_node('critic',critic_node)
wf.set_entry_point('writer')
wf.add_edge('writer','critic')
wf.add_conditional_edges('critic', route_by_review,
    {
        'go_end':END,
        "go_retry":'writer'  # 다시 writer 로 돌아간다 -> 반복
    })
app = wf.compile()
```
```
START → [writer] → [critic] ── PASS 또는 3회 ──→ END
           ↑           │
           └── RETRY ──┘
```
- 라우터 함수가 반환하는 문자열과 'add_conditional_edges'의 키 이름이 정확히 같아야 한다. 오타가 나면 에러가 난다.

----------------------
### 도구 사용 (Tool)
19번의 'create_agent'가 안에서 해주던 일을 그래프로 직접 만들어 본다.
#### [05_tools.py]
```
from typing import TypedDict, Annotated, Dict
from langchain_core.messages import BaseMessage, HumanMessage, ToolMessage
from langchain_core.tools import tool
from langgraph.graph import add_messages, StateGraph

class AgentState(TypedDict):
    # LangGraph 는 상태를 '덮어쓰기' 하는 것이 원칙이다.
    # Annotated[타입, add_messages] 를 주면 덮어쓰지 않고 리스트에 '추가'한다.
    messages:Annotated[list[BaseMessage],add_messages]

@tool
def multiply(a:int, b:int) -> int:
    """두 정수를 곱하는 계산기 도구 입니다. 곱셈이 필요할 때만 이 도구를 사용 하세요."""
    return a * b

tools = [multiply]
model = llm.bind_tools(tools) # 모델에게 사용할 수 있는 도구를 알려준다.
tools_dict = {t.name: t for t in tools} # {이름:도구} - 이름으로 도구를 찾기 위해

def agent_node(state:AgentState) -> Dict:
    """사용자의 질문을 받아 응답하는 노드"""
    resp = model.invoke(state['messages'])
    return {'messages':[resp]} # add_messages 덕분에 기존 메시지 뒤에 추가된다.

def tool_node(state:AgentState) -> Dict:
    """LLM 의 요청에 따라서 필요한 툴을 실행하는 노드"""
    last_msg = state['messages'][-1] # 마지막 AIMessage
    msg_list = []
    for call in last_msg.tool_calls:
        result = tools_dict[call['name']].invoke(call['args'])
        # 어떤 요청에 대한 결과인지 tool_call_id 로 짝을 맞춰준다.
        msg_list.append(ToolMessage(content=str(result),tool_call_id=call['id']))
    return {'messages':msg_list}

def should_continue(state:AgentState) -> str:
    """tool_calls 가 있으면 도구 실행, 없으면 종료"""
    return "call_tool" if len(state['messages'][-1].tool_calls) > 0 else "go_end"

wf = StateGraph(AgentState)
wf.add_node("agent",agent_node)
wf.add_node("tool",tool_node)
wf.set_entry_point("agent")
wf.add_conditional_edges("agent", should_continue,
    {"call_tool":"tool", "go_end":END})
wf.add_edge("tool","agent") # 도구 결과를 들고 다시 agent 로
app = wf.compile()
```
```
START → [agent] ── tool_calls 없음 ──→ END
          ↑  │
          │  └─ tool_calls 있음 → [tool]
          └──────────────────────────┘
```
|메시지|보내는 쪽|주요 내용|
|---|---|---|
|HumanMessage|사용자|content|
|AIMessage|LLM|content, tool_calls|
|ToolMessage|도구|content, tool_call_id|

----------------------
### 사람 승인 (Human in the Loop)
AI가 메일을 쓰면, 보내기 전에 사람이 확인하고 승인해야 발송한다.
#### [06_human_confirm.py]
```
from langgraph.checkpoint.memory import MemorySaver

wf = StateGraph(EmailState)
wf.add_node('writer',write_mail_node)
wf.add_node("send",send_mail_node)
wf.set_entry_point('writer')
wf.add_edge('writer','send')
wf.add_edge('send',END)

# checkpointer       : 멈춘 시점의 상태를 어디에 저장할 것인가?
# interrupt_before   : 어떤 노드 '전에' 멈출 것인가?
memory = MemorySaver()
app = wf.compile(checkpointer=memory, interrupt_before=['send'])

# thread_id : 어떤 실행인지 구분하는 id (나중에 이어서 실행할 때 필요)
config = {'configurable':{'thread_id': uuid.uuid4()}}
app.invoke({"title":"전사 야유회 참여 공지 메일"},config) # writer 까지 실행 후 멈춤

snap = app.get_state(config)
print(snap.values) # 현재 데이터 상태
print(snap.next)   # 다음에 실행될 노드 ('send',)

if input('발송 하시겠습니까?').lower().strip() == 'y':
    app.invoke(None, config) # None : 새 입력 없이 멈춘 곳부터 이어서 실행
```
#### [07_human_loop.py] - 거절하면 다시 쓰기
```
# writer 다음에 멈추고, 사람의 대답을 state 에 넣은 뒤 router 가 판단한다.
wf.add_conditional_edges('writer', router,
    {"go_send":"send", "go_write":"writer"})
app = wf.compile(checkpointer=MemorySaver(), interrupt_after=['writer'])

app.invoke({'title':title},config)
while True:
    if input('발송 하시겠습니까?').strip().upper() == 'Y':
        # update_state : 멈춰있는 동안 state 값을 바꾼다.
        # as_node="writer" : writer 가 바꾼 것처럼 처리 -> 다음은 router 로 진행
        app.update_state(config,{"approval":True}, as_node="writer")
        app.invoke(None,config)
        break
    else:
        app.update_state(config,{"approval":False}, as_node="writer")
        app.invoke(None,config) # 다시 writer 실행 -> 또 멈춤
```
| |interrupt_before|interrupt_after|
|---|---|---|
|멈추는 시점|지정 노드 실행 전|지정 노드 실행 후|
|용도|실행 전 승인 (발송, 결제)|결과를 보고 판단 (재작성 여부)|

----------------------
## Cloud (AWS EC2)
### EC2란?
AWS에서 빌려 쓰는 리눅스 컴퓨터(서버)이다. 내 PC에서만 돌던 FastAPI 서버를 EC2에 올리면 다른 사람도 접속할 수 있다.
- 접속 계정은 'ec2-user' (Amazon Linux 기준)
- 외부에서 접속하려면 보안 그룹(Security Group)에서 사용할 포트(8000, 11434, 3306 등)를 열어줘야 한다.

### 서버 준비
#### [01_ready.sh]
```
# npm<-node.js, pip<-python, yum <- linux 에서 사용하는 패키지 관리자
# sudo  : super user do (관리자 권한으로 실행)
# -y    : 설치 중 묻는 질문에 모두 YES
sudo yum upgrade -y

# 현재 시간 / 타임존 확인
date
timedatectl

# 타임존을 Asia/Seoul 로 바꿔주기 (기본은 UTC 라 한국보다 9시간 느림)
sudo timedatectl set-timezone Asia/Seoul
```

### Python + FastAPI 배포
#### [02_python.sh]
```
# 1. python 설치
sudo yum install -y python3.14 python3.14-pip

# 2. 작업 폴더 생성 및 이동
mkdir app
cd app

# 3. 가상환경 생성 및 실행
python3.14 -m venv venv
source venv/bin/activate

pip install --upgrade pip
pip install uv

# requirements.txt 작성 (vim : i 입력모드 -> ESC -> :wq 저장 후 종료)
vim requirements.txt
uv pip install -r requirements.txt

# 4. 실행
# --workers 2 : 요청을 처리하는 프로세스를 2개 띄운다.
uvicorn main:app --host=0.0.0.0 --port=8000 --workers 2

# 터미널을 꺼도 멈추지 않고 실행하는 방법
# nohup      : 접속을 끊어도 종료되지 않게 해준다.
# > uvicorn.log : 실행 내용을 uvicorn.log 로 남기겠다.
# 2>&1       : 에러로그(2)도 표준출력(1)과 같은 곳으로 보내라
#              2>1 로 쓰면 '1' 이라는 파일에 저장하라는 뜻이 되어서 & 를 붙인다.
# &          : 백그라운드로 실행 (터미널을 계속 쓸 수 있게)
nohup uvicorn main:app --host=0.0.0.0 --port=8000 --workers 2 > uvicorn.log 2>&1 &

# 로그확인
tail -f uvicorn.log   # 실시간으로 계속 보기
cat uvicorn.log       # 한번 읽기

# 5. 끄기
# lsof : LiSt Open Files, -i : 인터넷(포트) 기준
sudo lsof -i :8000    # 8000 번 포트를 쓰는 프로세스의 PID 확인
kill -9 [PID]         # 해당 프로세스 강제 종료

deactivate            # 가상환경 종료
```

### Ollama 설치
#### [03_ollama.sh]
```
# 설치 및 확인
curl -fsSL https://ollama.com/install.sh | sh
sudo systemctl status ollama

# 모델 설치 (/bye 로 종료)
ollama run gemma4:e2b

# 기본은 localhost:11434 에서만 접속 가능
sudo lsof -i :11434

# 다른 IP 에서도 사용할 수 있도록 개방
sudo systemctl edit ollama.service
# 아래 내용 입력 후 Ctrl+O -> Enter(저장) -> Ctrl+X(종료)
[Service]
Environment="OLLAMA_HOST=0.0.0.0"

# 설정 다시 읽고 재시작
sudo systemctl daemon-reload
sudo systemctl restart ollama
```
- 서버 사양이 작기 때문에 로컬에서 쓰던 e4b 대신 더 작은 'gemma4:e2b' 모델을 사용했다.

### MariaDB 설치
#### [04_db.sh]
```
# 설치 및 실행
sudo yum install -y mariadb1011-server mariadb1011
sudo systemctl start mariadb
sudo systemctl enable mariadb   # 서버가 켜지면 자동으로 같이 켜지도록 등록
sudo systemctl status mariadb

# 관리자(root) 계정 보안 설정
sudo mysql_secure_installation
# Switch to unix_socket authentication? n
# Change the root password? n
# Remove anonymous users? Y              (익명유저 삭제)
# Disallow root login remotely? Y        (원격 root 접속 제한)
# Remove test database and access to it? Y (테스트 DB 삭제)
# Reload privilege tables now? Y         (권한 적용)

# root 로 접속
sudo mysql -u root -p

-- USER 생성 : '%' 는 모든 IP 에서 접속 허용
CREATE USER 'web_user'@'%' IDENTIFIED BY '비밀번호';
SELECT user,password FROM mysql.user;

-- 권한 부여 : GRANT [권한 종류] ON [DB.테이블] TO [유저]
GRANT ALL PRIVILEGES ON *.* TO 'web_user'@'%';
```
#### systemctl 자주 쓰는 명령
|명령|의미|
|---|---|
|start|지금 실행|
|stop|지금 종료|
|restart|껐다 켜기|
|enable|부팅할 때 자동 실행 등록|
|status|실행 상태 확인|
