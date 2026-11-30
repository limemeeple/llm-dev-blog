---
title: "19. LangChain 2"
date: 2026-09-08
draft: false
tags: ["langchain", "agent", "tool"]
categories: ["STUDY"]
summary: "이어드림2026 서비스 개발 수업 정리"
weight: 19
---
### Agent란?
지금까지의 체인은 '프롬프트 → 모델 → 답변'으로 순서가 정해져 있었다.

Agent는 모델이 질문을 보고 **어떤 도구(Tool)를 쓸지 스스로 판단**해서 실행하고, 그 결과를 보고 답변을 만든다.
```
질문: "3 곱하기 7은?"
  ↓ 모델이 판단 : multiply 도구가 필요하다
  ↓ multiply(a=3, b=7) 실행 → 21
  ↓ 도구 결과를 보고 답변 생성
답변: "21"
```
- 도구 호출(tool calling)을 지원하는 모델이어야 한다. 수업에서는 'gemma4:e4b'를 사용했다.

----------------------
### 도구 만들기
#### [04_agent > tools.py]
```
from langchain_core.tools import tool

# @tool 이 달린 함수의 doc-string 을 AI 가 읽고 어디에 쓸지 결정한다.
@tool
def multiply(a:int, b:int) -> int:
    """두 수를 곱하는 도구 입니다. 수식기호 '*' 또는 'x' 를 인식합니다."""
    return a * b

@tool
def plus(a:int, b:int) -> int:
    """두 수를 더하는 도구 입니다. 수식기호 '+' 를 인식합니다."""
    return a + b

@tool
def minus(a:int, b:int) -> int:
    """두 수를 빼는 도구 입니다. 수식기호 '-' 를 인식합니다."""
    return a - b

@tool
def divide(a:int, b:int) -> float:
    """두 수를 나누는 도구 입니다. 수식기호 '/' 를 인식합니다."""
    return a / b
```
#### 도구에서 중요한 3가지
|항목|모델이 알게 되는 것|
|---|---|
|함수 이름|도구 이름|
|doc-string|언제 이 도구를 써야 하는지|
|타입 힌트|어떤 값을 넣어야 하는지 (a:int, b:int)|

- doc-string을 대충 쓰면 모델이 엉뚱한 도구를 고르거나 도구를 안 쓴다.

----------------------
### Agent 만들기
#### [04_agent > agent_service.py]
```
import logging

import langchain
from langchain.agents import create_agent
from langchain_core.prompts import ChatPromptTemplate
from langchain_ollama import ChatOllama

from tools import plus, minus, multiply, divide

# 추론 과정을 확인하기 위한 로그 설정
logging.basicConfig(level=logging.INFO)
langchain.debug = True

# ollama run gemma4:e4b
# temperature=0 : 매번 같은 답을 하도록 (계산은 창의성이 필요 없다)
model = ChatOllama(model="gemma4:e4b", temperature=0)
tools = [plus,minus,multiply,divide]          # 도구 등록
agent = create_agent(model=model,tools=tools) # 에이전트 생성

prompt = ChatPromptTemplate.from_messages([
    ("system","당신은 사칙연산 전문가 입니다. 값 a 와 값 b, 연산자가 주어지면 연산 후 답을 반환하는 작업을 수행하세요."),
    ("user","{message}")
])

def calc_tool(msg):
    chain = prompt|agent
    resp = chain.invoke({"message":msg})
    print('---AI의 생각 과정 및 도구 실행 모니터링---')
    for i,message in enumerate(resp['messages']):
        print(f'[STEP{i}]     {message}')

    return resp['messages'][-1].content # 마지막 메시지가 최종 답변
```
#### resp['messages'] 안에 쌓이는 순서
```
[STEP0] HumanMessage  : a=3,b=7 일 경우 3*7 를 계산해서...
[STEP1] AIMessage     : tool_calls=[multiply(a=3, b=7)]   ← 도구를 쓰겠다고 판단
[STEP2] ToolMessage   : 21                                ← 도구 실행 결과
[STEP3] AIMessage     : 21                                ← 최종 답변
```

----------------------
### Agent 서비스 (AI 비서)
날씨, 날짜, 주식 도구를 주고 질문에 맞는 도구를 골라 쓰게 만든다.
#### [05_agent_service > tools.py]
```
from datetime import datetime
from langchain_core.tools import tool

@tool
def check_weather(location:str) -> str:
    """특정 지역의 현재(오늘) 날씨를 확인하는 도구입니다."""
    print(f"{location} 지역 날씨 데이터 크롤링")
    return f"요청하신 {location} 지역은 현재 맑습니다."

@tool
def now_date() -> str:
    """현재(오늘) 날짜와 시간을 확인해주는 도구 입니다."""
    return datetime.now().strftime("%Y-%m-%d %H:%M:%S")

@tool
def check_stock() -> str:
    """현재(오늘) 주식시장의 현황을 알려주는 도구 입니다."""
    print("주요 뉴스사이트에서 주식 정보 크롤링")
    return "오늘의 주식시장은 나쁘지 않습니다."
```
#### [05_agent_service > agent_service.py]
```
from langchain.agents import create_agent
from langchain_ollama import ChatOllama

from tools import check_stock, check_weather, now_date

llm = ChatOllama(model="gemma4:e4b")
tools = [check_stock,check_weather, now_date]

# 시스템 명령
sys_prompt = """
당신은 도구를 사용할수 있는 AI 비서 입니다.
질문에 답하기 위해서 필요하다면 도구를 활용하세요.
[출력규칙]
1. 답변은 오직 한글로 해 주세요.
2. '실시간 데이터가 아니다.', 'API가 필요하다.' 같은 불필요한 주의사항은 붙이지 마세요.
3. 도구를 활용한 결과는 오직 결과만 깔끔하게 한국어 문장으로 정리해서 답하세요.
"""

# 이번에는 ChatPromptTemplate 대신 system_prompt 로 바로 전달
agent = create_agent(llm,tools=tools, system_prompt=sys_prompt)

def start_agent(query:str):
    # stream_mode="updates"  : 주요 과정(모델, 도구)이 끝날 때마다 출력
    # stream_mode="messages" : 타이핑 하듯이 토큰 단위로 출력
    for chunk in agent.stream({"messages":[("user",query)]}, stream_mode="messages"):
        # chunk[0] 에 tool_calls 속성이 있으면 AIMessage, 없으면 ToolMessage
        # 도구 실행 결과는 화면에 보여주지 않고 AI 답변만 보낸다.
        if hasattr(chunk[0],"tool_calls"):
            text = chunk[0].content
            if text != '':
                yield text
```
#### [05_agent_service > main.py]
```
from fastapi import FastAPI
from pydantic import BaseModel
from starlette.responses import StreamingResponse

from agent_service import start_agent

# POST 파라미터를 Dict 대신 class 로 받기
class ChatModel(BaseModel):
    q:str

app = FastAPI()

@app.post("/ask/chat")
def ask_chat(param:ChatModel):
    return StreamingResponse(start_agent(param.q), media_type="text/plain")
```
- Dict로 받으면 'info['q']'처럼 꺼내야 하고 키가 없어도 모른다. class(Pydantic)로 받으면 'param.q'로 쓰고, 'q'가 빠지면 FastAPI가 알아서 422 에러를 낸다.

#### stream_mode 비교
| |updates|messages|
|---|---|---|
|단위|단계(모델/도구)가 끝날 때마다|토큰 하나씩|
|chunk 모양|{'model': {'messages': [...]}}|(메시지조각, 메타데이터)|
|느낌|한 문단씩 툭툭|타이핑 하듯이|

----------------------
### 번외 : 이미지 분류 (HuggingFace pipeline)
LangChain은 아니지만 같은 방식(FastAPI + 모델)으로 업로드한 이미지를 분류했다.
#### [06_image_class > image_service.py]
```
from transformers import pipeline

# 모델 이름만 주면 해당 작업(이미지 분류)에 맞는 pipeline 을 만들어준다.
vision = pipeline(model="google/vit-base-patch16-224")

def class_img(img_path):
    result = vision(img_path) # [{'label': 'tabby cat', 'score': 0.93}, ...]
    return result[0]          # 확률이 가장 높은 결과 하나
```
