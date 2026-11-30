---
title: "18. LangChain 1"
date: 2026-09-07
draft: false
tags: ["langchain", "ollama", "streaming"]
categories: ["STUDY"]
summary: "이어드림2026 서비스 개발 수업 정리"
weight: 18
---
### LangChain이란?
LangChain은 LLM(대형 언어 모델)을 앱에 붙일 때 쓰는 파이썬 라이브러리이다.

프롬프트, 모델, 출력 처리를 각각 부품으로 만들고 '|'(파이프)로 이어서 하나의 체인으로 실행한다. 이렇게 잇는 문법을 LCEL(LangChain Expression Language)이라고 한다.
```
chain = prompt | model | StrOutputParser()
```
|부품|역할|
|---|---|
|ChatPromptTemplate|system / user 메시지 틀을 만든다|
|ChatOllama|로컬 Ollama 모델을 호출한다|
|StrOutputParser|AIMessage 객체에서 글자만 꺼낸다|

----------------------
### 스트리밍 응답
ChatGPT처럼 답변이 한 글자씩 나오게 만든다.
#### [01_start > ollama_router.py]
```
from typing import Dict

from fastapi import APIRouter
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_ollama import ChatOllama
from starlette.responses import StreamingResponse

router = APIRouter(prefix="/ask", tags=["ask"])
model = ChatOllama(model="exaone3.5:2.4b")

prompt = ChatPromptTemplate.from_messages([
    ("system","당신은 어려운 기술을 알기쉽게 설명해주는 전문가 입니다."),
    ("user","{topic} 에 대해서 설명해 주세요")
])

@router.post("/stream")
def get_answer(info:Dict[str,str]):
    # content 부분은 지속적으로 데이터를 줘야 한다.
    # return 은 여러번 할 수 없다.
    # StreamingResponse 안에서 지속적으로 실행하며 데이터를 줄 함수가 필요하다.
    return StreamingResponse(output_str(info['q']),media_type="text/plain")

def output_str(q):
    chain = prompt|model|StrOutputParser()
    # invoke : 답변이 다 만들어진 뒤 한 번에 받음
    # stream : 만들어지는 대로 조각(chunk)을 하나씩 받음
    for chunk in chain.stream({"topic":q}):
        yield chunk # return 과 달리 함수가 끝나지 않고 다음 요청을 기다린다.
```
#### return과 yield
| |return|yield|
|---|---|---|
|반환 횟수|한 번 반환하고 함수 종료|여러 번 반환 가능|
|함수 상태|끝남|멈춘 자리에서 대기|
|용도|일반 응답|StreamingResponse에 조각을 하나씩 전달|

#### [03_chat > view > chat.html] (스트림 받는 부분)
```
const {data} = await axios({
    method: 'post',
    url:'/ask/chat',
    data: {q:inputBox.value},
    responseType: 'stream', // 스트림 타입 설정
    adapter: 'fetch'        // 브라우저에서는 fetch 어댑터를 써야 실시간으로 받을 수 있다.
});
const reader = data.getReader();   // 조각을 하나씩 읽는 도구
const decoder = new TextDecoder(); // 스트림은 바이너리로 오기 때문에 텍스트로 변환이 필수

while (true) {
    const { done, value } = await reader.read();
    if (done) break;                 // 서버가 다 보냈으면 종료
    fullResponse += decoder.decode(value);
    chatBox.innerHTML = md.render(fullResponse); // 마크다운으로 변환해서 표시
}
```

----------------------
### 출력 구조화 (Structured Output)
LLM의 답변은 기본적으로 자유로운 문장이다. 프로그램에서 쓰려면 정해진 형식(JSON)으로 받아야 한다.
#### [02_review > review_model.py]
```
from pydantic import BaseModel, Field

# Field 의 description 을 모델이 읽고 그 형식에 맞춰 답을 채운다.
class ReviewAnalysis(BaseModel):
    sentiment:str = Field(description="긍정,부정,중립 중 하나")
    score:int = Field(description="1점부터 5점 까지의 만족도 점수, 절대 1보다 작지 않고 5보다 크지 않은 정수여야함")
    summary:str = Field(description="리뷰 핵심 내용을 한줄 요약")
```
#### [02_review > main.py]
```
from fastapi import FastAPI
from langchain_core.prompts import ChatPromptTemplate
from langchain_ollama import ChatOllama

from review_model import ReviewAnalysis

app = FastAPI()
model = ChatOllama(model="exaone3.5:2.4b")

prompt = ChatPromptTemplate.from_messages([
    ("system","당신은 리뷰 분석가 입니다. 리뷰를 분석하여 지정된 형식으로 반드시 한글로만 답변하세요. score의 최고점은 5점 입니다."),
    ("human","리뷰 : {review}")
])

# 출력 구조화 선언 - 답변을 ReviewAnalysis 객체로 받는다.
structured_model = model.with_structured_output(ReviewAnalysis)

@app.get("/review/analysis")
def get_structured(review:str):
    chain = prompt | structured_model
    result = chain.invoke({'review':review})
    # model_dump() : 객체를 dict 로 변환 -> fastapi 가 json 으로 자동 변환
    # model_dump_json() : json 문자열로 변환 (받는 쪽에서 JSON.parse() 필요)
    return result.model_dump()
```
```
리뷰 : "배송은 빨랐는데 포장이 좀 아쉬웠어요"
  ↓
{"sentiment": "중립", "score": 3, "summary": "배송은 빠르나 포장이 아쉬움"}
```
- 'StrOutputParser'를 쓰지 않는다. 결과가 문자열이 아니라 객체로 나오기 때문이다.

----------------------
### 대화 기억하기 (History)
LLM은 이전 대화를 기억하지 못한다. 매번 지난 대화를 같이 보내줘야 이어서 대답한다.
#### [03_chat > ollama_service.py]
```
from langchain_core.messages import HumanMessage, AIMessage
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_ollama import ChatOllama

model = ChatOllama(model="exaone3.5:2.4b")

conversation_history = [] # 대화저장 리스트

prompt = ChatPromptTemplate.from_messages([
    ("system","당신은 답변 전문 AI 모델 입니다. 주어진 질문에 대해서 핵심만 간단히 대답하세요"),
    MessagesPlaceholder(variable_name="history"), # 대화내용을 history 라는 이름으로 이 자리에 넣는다.
    ("user","{query}")
])

chain = prompt|model # StrOutputParser 없이 조립

def chat_answer(query:str):
    answer = ''
    for chunk in chain.stream({'query':query,'history':conversation_history}):
        answer += chunk.content # StrOutputParser() 를 안 써서 .content 로 글자를 꺼낸다.
        yield chunk.content

    # 답변이 끝나면 질문과 답변을 history 에 저장
    conversation_history.append(HumanMessage(content=query))
    conversation_history.append(AIMessage(content=answer))
```
#### 실제로 모델에 들어가는 내용
```
[system] 당신은 답변 전문 AI 모델 입니다...
[human]  내 이름은 철수야          ← history
[ai]     안녕하세요 철수님!         ← history
[human]  내 이름이 뭐라고?          ← 이번 질문
```
- 대화가 길어질수록 보내는 양이 늘어나서 느려지고, 모델이 받을 수 있는 길이(context)를 넘을 수 있다.
- 이 코드는 리스트 하나를 모든 사용자가 같이 쓰기 때문에 실습용이다. 실제 서비스는 사용자별로 history를 따로 저장해야 한다.
