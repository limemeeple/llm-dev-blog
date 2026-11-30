---
title: "17. FastAPI"
date: 2026-09-02
draft: false
tags: ["fastapi", "uvicorn", "jwt"]
categories: ["STUDY"]
summary: "이어드림2026 서비스 개발 수업 정리"
weight: 17
---
### FastAPI란?
FastAPI는 파이썬으로 API 서버를 만드는 웹 프레임워크이다.

이름처럼 빠르고, 코드가 짧다. 함수 위에 '@app.get("/")' 같은 데코레이터만 붙이면 그 함수가 하나의 주소(API)가 된다.

- 타입 힌트('item_id:int')를 보고 파라미터 검사와 변환을 알아서 해준다.
- 서버를 띄우면 '/docs' 주소에 API 문서(Swagger)가 자동으로 만들어진다.
- 비동기('async')를 기본으로 지원한다.

#### FastAPI와 Uvicorn
FastAPI는 '어떤 주소로 오면 무엇을 할지' 정하는 프레임워크이고, 실제로 요청을 받아주는 서버는 따로 필요하다. 그게 Uvicorn이다.
|구분|역할|
|---|---|
|FastAPI|라우트(주소)와 처리 로직을 정의|
|Uvicorn|요청을 받아서 FastAPI에 넘겨주는 ASGI 서버|
|Starlette|FastAPI가 내부에서 쓰는 기반 라이브러리 (Request, Response 등)|

----------------------
### 시작하기
#### [01_start > main.py]
```
# uv pip install fastapi uvicorn
# uvicorn main:app --host=0.0.0.0 --reload
from fastapi import FastAPI

app = FastAPI() # 앱 객체 생성

# '/' 주소로 GET 요청이 오면 아래 함수를 실행한다.
@app.get("/")
def main():
    # dict 를 반환하면 자동으로 JSON 으로 바꿔서 응답한다.
    return {"message":"안녕하세요 FastAPI 입니다."}
```
#### 실행 명령어 읽는 법
```
uvicorn main:app --host=0.0.0.0 --reload
```
- 'main' : 실행할 파일 이름 (main.py)
- 'app' : 그 파일 안에 있는 FastAPI 객체 이름
- '--host=0.0.0.0' : 내 PC 말고 다른 기기에서도 접속할 수 있게 연다. 생략하면 127.0.0.1(나만 접속)
- '--reload' : 코드를 저장하면 서버가 자동으로 재시작된다. 개발할 때만 쓴다.

실행 후 'http://127.0.0.1:8000/docs' 로 들어가면 만든 API를 바로 테스트해볼 수 있다.

----------------------
### Request 객체
#### [02_request > main.py]
```
from fastapi import FastAPI
from starlette.requests import Request

app = FastAPI()

@app.get("/")
def main(req:Request): # 매개변수에 Request 를 선언하면 요청 정보가 들어온다.
    print(f'method : {req.method}') # GET, POST ...
    print(f'url:{req.url}')         # 요청한 전체 주소
    return {"info":f"{req.method} {req.url}"}

@app.get("/setInfo") # 이게 path
def setInfo(req:Request):
    print(f'host : {req.client.host}:{req.client.port}') # 요청한 사람의 ip:port
    print(f'path:{req.url.path}') # domain:port 뒤에 오는 주소
    
    # /setInfo?userName=홍길동&gender=male&hobby=영화&hobby=게임&hobby=축구
    name = req.query_params.get("userName")   # 값 하나 가져오기
    gender = req.query_params.get("gender")
    hobby = req.query_params.getlist("hobby") # 같은 이름이 여러 개면 리스트로 가져오기
    print(f'name:{name}')
    print(f'gender:{gender}')
    print(f'hobby:{hobby}')
    return {"msg":"OK"}
```
#### URL 구조
```
http://127.0.0.1:8000/setInfo?userName=홍길동&hobby=영화&hobby=게임
└─────── host ──────┘└─path─┘└──────────── query string ─────────────┘
```
- '?' 뒤로 오는 부분이 쿼리 스트링이고 '키=값' 쌍을 '&'로 이어 붙인다.
- 'get()'은 첫번째 값 하나만, 'getlist()'는 같은 키의 값을 전부 리스트로 준다. 체크박스처럼 여러 개를 고르는 값은 'getlist()'를 써야 한다.

----------------------
### 파라미터 받기
#### [03_param > main.py]
```
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def main():
    return {"msg":"main page"}

# 1. Query Parameter
# /items?skip=10&limit=10
# 함수의 매개변수 이름 = 쿼리스트링의 키 이름
@app.get("/items")
def read_name(skip:int, limit:int):
    return {"skip":skip,"limit":limit}

# 2. Path Parameter
# /items/id/00033A
# 주소 안의 {item_id} 자리에 들어온 값이 매개변수로 들어온다.
@app.get("/items/id/{item_id}")
def read_id(item_id:str):
    return {"item_id":item_id}
```
#### Query Parameter vs Path Parameter
| |형태|주로 쓰는 곳|
|---|---|---|
|Query|/items?skip=10&limit=10|검색, 정렬, 페이징 같은 옵션|
|Path|/items/id/00033A|특정 자원 하나를 가리킬 때|

#### 타입 힌트가 하는 일
- 'skip:int'라고 적으면 문자열 "10"을 숫자 10으로 바꿔서 넣어준다.
- '/items?skip=abc' 처럼 숫자가 아닌 값이 오면 함수를 실행하지 않고 422 에러를 돌려준다.
- Request 객체에서 'query_params.get()'으로 꺼내는 것보다 훨씬 간단하다.

----------------------
### 정적 파일과 Redirect
#### [04_calc > main.py]
```
import time
from fastapi import FastAPI
from starlette.responses import RedirectResponse
from starlette.staticfiles import StaticFiles

app = FastAPI()
# /view 라는 주소로 들어오면 이건 API 주소가 아니라 view 폴더 안의 파일을 보여줘라
app.mount('/view',StaticFiles(directory='view'))

@app.get("/")
def main():
    # redirect : 특정 주소로 이동
    return RedirectResponse("/view/index.html")

@app.get("/calc")
def calc(val1:int,oper:str,val2:int):
    print(f'{val1} {oper} {val2} = ?')
    time.sleep(5) # 오래 걸리는 작업이라고 가정
    result = 0
    if oper == '+':
        result = val1 + val2
    elif oper == '-':
        result = val1 - val2
    elif oper == '*':
        result = val1 * val2
    else :
        result = val1 / val2

    return {"result": result}
```
#### [04_calc > view > index.html]
```
<!-- form 의 input name 이 그대로 쿼리스트링의 키가 된다. -->
<!-- /calc?val1=3&oper=%2B&val2=5 -->
<form action="/calc" method="get">
    <input type="text" name="val1" value=""/>
    <select name="oper">
        <option value="+">+</option>
        <option value="-">-</option>
        <option value="*">*</option>
        <option value="/">/</option>
    </select>
    <input type="text" name="val2" value=""/>
    <input type="submit" value="전송"/>
</form>
```
- 'mount'는 특정 주소를 폴더와 연결한다. html, css, 이미지 같은 정적 파일을 보여줄 때 쓴다.
- form 전송은 동기 방식이라 결과가 올 때까지(5초) 화면이 멈추고, 응답이 오면 페이지 전체가 JSON 결과로 바뀐다.

----------------------
### 비동기 방식과 CORS
#### [05_async > main.py]
```
import time
from fastapi import FastAPI
from starlette.middleware.cors import CORSMiddleware
from starlette.responses import RedirectResponse
from starlette.staticfiles import StaticFiles

app = FastAPI()

# /view 라는 요청이 오면 view 폴더로 이동 시켜라
app.mount("/view",StaticFiles(directory="view"))

# CORS : Cross Origin Resource Sharing
# MiddleWare : 특정 라우트로 가기전에 접근되는 곳(함수)
app.add_middleware(CORSMiddleware,
                   allow_origins=["*"], allow_methods=["*"]) # 모든 출처, 모든 메서드 허용

@app.get("/")
def main():
    return RedirectResponse("/view/index.html")

@app.get("/send")
def send(msg):
    print(f'msg={msg}')
    time.sleep(5)
    return {"result":f"보낸메시지-{msg}"}
```
#### [05_async > view > index.html]
```
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
...
<input type="text" name="msg" value=""/>
<input type="button" value="전송" onclick="send()"/>

<script>
    async function send(){
        let msg = document.querySelector('input[name="msg"]').value;
        // axios : 페이지 이동 없이 서버에 요청을 보내는 라이브러리
        // await : 응답이 올 때까지 이 함수 안에서만 기다린다. (화면은 멈추지 않음)
        let {data} = await axios.get('/send?msg='+msg);
        console.log(data);
        console.log('전송 종료');
    }
</script>
```
#### 동기 vs 비동기
| |동기 (form submit)|비동기 (axios)|
|---|---|---|
|요청 방식|페이지 전체를 새로 요청|필요한 데이터만 요청|
|기다리는 동안|화면이 멈춤|다른 작업 가능|
|결과|새 페이지로 바뀜|JS로 받아서 원하는 곳에 표시|

#### CORS란?
- 브라우저는 보안상 '다른 출처(도메인, 포트)'로 보내는 요청을 기본적으로 막는다.
- 예를 들어 'localhost:3000'(프론트)에서 'localhost:8000'(FastAPI)으로 요청하면 포트가 달라서 다른 출처다.
- 서버가 '이 출처는 허용한다'고 응답 헤더에 알려줘야 브라우저가 막지 않는다. 그걸 해주는 게 'CORSMiddleware'다.
- '["*"]'는 전부 허용이라 실습용이고, 실제 서비스에서는 허용할 주소만 적는다.

#### 미들웨어(Middleware)
```
요청 → [미들웨어] → 라우트 함수(@app.get) → [미들웨어] → 응답
```
모든 요청이 라우트에 도착하기 전에 거쳐가는 곳이다. CORS 검사, 로그 남기기, 인증 확인 같은 공통 작업을 여기서 한다.

----------------------
### 파일 업로드
#### [06_file_upload > requirements.txt]
```
# web F/W & sever
fastapi
uvicorn

# upload (파일 같은 form-data 를 받으려면 꼭 필요)
python-multipart
```
#### [06_file_upload > main.py]
```
# uv pip install -r requirements.txt
import logging
import os
import shutil
import traceback
import uuid
from typing import List

from fastapi import FastAPI, UploadFile
from starlette.middleware.cors import CORSMiddleware
from starlette.responses import RedirectResponse, FileResponse
from starlette.staticfiles import StaticFiles

app = FastAPI()

# 일반 print 로그의 단점
# 로그가 찍힌 시간, 위치 등을 알 수 없다.
# DEBUG > INFO > WARNING > ERROR > CRITICAL
logging.basicConfig(
    level=logging.INFO, # INFO 이상만 출력
    format='%(levelname)s:     [%(name)s] %(message)s - %(asctime)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)

logger = logging.getLogger(__name__)
logger.info("logger test!!")

FILE_PATH = './upload'

# 특정 경로에 폴더 생성
if not os.path.exists(FILE_PATH):
    os.makedirs(FILE_PATH)
    logger.info(f"{FILE_PATH} 생성!")

app.mount("/view",StaticFiles(directory="view"))
app.mount("/images",StaticFiles(directory=FILE_PATH)) # 업로드한 이미지를 /images/파일명 으로 볼 수 있다.
app.add_middleware(CORSMiddleware,allow_origins=["*"], allow_methods=["*"])

@app.get("/")
def main():
    return RedirectResponse("/view/upload.html")

@app.post("/upload")
def upload(files: List[UploadFile]): # 여러 파일을 한번에 받는다.
    msg = "파일업로드에 실패 했습니다."
    try:
        for file in files:
            logger.info(f'file name : {file.filename}') # img.png -> 12345679.png
            ori_filename = file.filename
            # 1. 파일명과 확장자 분리
            # name,ext = ori_filename.split('.') # . 을 기준으로 나눈다. (my.img.png 처럼 . 이 여러개면 에러)
            name,ext = os.path.splitext(ori_filename)  # 확장자 기준으로 나눈다.
            logger.info(f'{name} / {ext}')
            # 2. 파일명 변경 + 3. 새로운파일명 + 확장자
            new_filename = f'{uuid.uuid4()}{ext}'
            logger.info(f'new file name = {new_filename}')
            # 4. 파일 저장
            save_path = f'{FILE_PATH}/{new_filename}'
            # open(파일을 읽는 함수)
            # w:write, r:read, b:binary, t:text, +:read&write
            # with 는? 자원을 사용한 후 로직이 종료되면 함께 닫아준다.
            with open(save_path,'wb') as file_obj:
                shutil.copyfileobj(file.file,file_obj)

            msg = "파일 업로드에 성공 했습니다."
    except Exception as e:
        logger.error(e)
        logger.error(traceback.format_exc()) # 상세 에러로그 보기

    return {"msg":msg}

@app.get("/files")
def files():
    # 특정 경로의 파일 리스트를 가져옴
    file_list = os.listdir(FILE_PATH)
    logger.info(file_list)
    return {"files":file_list}

@app.get("/delete")
def delete(filename:str):
    path = f'{FILE_PATH}/{filename}'
    if os.path.exists(path):
        os.remove(path)
    return RedirectResponse("/view/file_list.html")

@app.get("/download")
def download(filename:str):
    path = f'{FILE_PATH}/{filename}'
    if os.path.exists(path):
        # octet-stream : 브라우저가 열지 않고 '다운로드'하게 만든다.
        return FileResponse(path,media_type="application/octet-stream",filename=filename)
    else:
        return {"msg":"해당 파일이 없습니다."}
```
#### 파일명을 uuid로 바꾸는 이유
- 서로 다른 사람이 'image.png'를 올리면 나중 파일이 앞 파일을 덮어쓴다.
- 'uuid4()'는 겹칠 일이 거의 없는 랜덤 문자열을 만들어준다.
```
image.png  →  3f2b8c1e-7a4d-4e2f-9b1a-0c5d6e7f8a9b.png
```

#### print 대신 logging
|레벨|용도|
|---|---|
|DEBUG|개발 중 자세한 확인용|
|INFO|정상 동작 기록|
|WARNING|문제는 아니지만 주의|
|ERROR|기능이 실패함|
|CRITICAL|서비스가 멈출 정도의 심각한 문제|

'level=logging.INFO'로 설정하면 INFO 이상만 출력된다. 운영 서버에서는 레벨만 올려서 DEBUG 로그를 한번에 끌 수 있다.

----------------------
### 스케줄러 (APScheduler)
정해진 시간마다 자동으로 작업을 실행하고 싶을 때 쓴다. (DB 정리, 크롤링, 데이터 분석 등)
#### [07_scheduler > jobs.py]
```
# 주기적으로 수행할 작업(함수) 목록들
def task1(job):
    print(f'{job} 에 관련된 데이터베이스 작업')

def task2(job):
    print(f'{job} 에 관련된 크롤링 작업')

def task3(job):
    print(f'{job} 에 관련된 데이터분석 작업')
```
#### [07_scheduler > scheduler.py]
```
from apscheduler.schedulers.asyncio import AsyncIOScheduler

from jobs import task1, task2, task3

def sch_start():
    # 1. 객체 생성
    # FastAPI 가 비동기(asyncio) 기반이라 AsyncIOScheduler 를 사용한다.
    sch = AsyncIOScheduler()

    # 2. 스케쥴러 객체에 할 일을 등록
    # 실행함수,주기,상세주기,아이디,매개변수
    # 2-1. 단발성 주기 (정해진 시간에 한 번)
    sch.add_job(task1,'date',
                run_date='2026-09-09 15:20:00',
                id='task1',
                args=['Fast API'])

    # 2-2. 주기적 실행(초,분,시)
    # seconds, minutes, hours
    sch.add_job(task2,'interval',
                seconds=10,
                id='task2',
                args=['News 사이트'])

    # 2-3. 주기적실행(cron)
    # second=0-59, */5(5초마다)
    # minute=0-59, */5
    # hour=0-23
    # day_of_week= SUN-SAT
    # day=1-31
    # month=1-12
    sch.add_job(task3,'cron',
                minute='*/1',             # 1분마다
                day_of_week='MON-FRI',    # 평일에만
                id='task3',
                args=['수집한 데이터']
                )
    return sch # 반환
```
#### [07_scheduler > main.py]
```
from fastapi import FastAPI
from scheduler import sch_start

app = FastAPI()
sch = sch_start()

@app.get("/")
@app.get("/start") # 데코레이터를 두 개 붙이면 두 주소 모두 같은 함수를 실행한다.
async def start():
    if not sch.running:
        sch.start()   # 처음 실행
    else:
        sch.resume()  # 멈춰 있던 걸 다시 실행
    return {'msg':'scheduler 실행'}

@app.get("/stop")
async def stop():
    sch.pause() # 일시정지
    #sch.shutdown() # 완전히 닫는다.
    return {'msg':'scheduler 정지'}

@app.get("/pause/{task_id}")
def pause_job(task_id:str):
    sch.pause_job(task_id) # add_job 할때 준 id 로 특정 작업만 멈춘다.
    return {'msg':f'{task_id} 일시정지'}

@app.get("/resume/{task_id}")
def resume(task_id:str):
    sch.resume_job(task_id)
    return {'msg':f'{task_id} 다시실행'}
```
#### 트리거 3가지
|트리거|의미|예시|
|---|---|---|
|date|정해진 날짜/시간에 한 번|2026-09-09 15:20:00에 실행|
|interval|일정 간격마다 반복|10초마다|
|cron|달력 기준 규칙으로 반복|평일 매 1분마다|

- 'pause()'는 다시 'resume()'할 수 있지만 'shutdown()'은 완전히 끝내기 때문에 다시 'start()'할 수 없다.

----------------------
### Router로 Ollama 연결
API가 많아지면 main.py 하나에 다 넣기 힘들다. 'APIRouter'로 기능별 파일을 나누고 main에서 등록한다.
#### [08_ollama > requirements.txt]
```
fastapi
uvicorn

langchain-core
langchain-ollama
```
#### [08_ollama > ollama_router.py]
```
# ollama model 확인방법
# 1. huggingface.co 에서 App 이 ollama 이거나 파일 뒤 GGUF 가 붙은 모델 사용
# 2. ollama.com/search
from typing import Dict, Any

from fastapi import APIRouter
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_ollama import ChatOllama

# prefix : 이 라우터의 모든 주소 앞에 /ask 가 붙는다.
# tags : /docs 문서에서 묶어서 보여줄 이름
router = APIRouter(prefix="/ask",tags=["ask"])

# 모델 생성
model = ChatOllama(model="exaone3.5:2.4b")

# 프롬프트 틀 제작(system and user)
prompt = ChatPromptTemplate.from_messages([
    ("system","당신은 쉽게 정보를 전달해주는 AI 분야 전문가 입니다. 알기쉽게 예시를 주면서 설명하세요"),
    ("user","{topic} 에 대해서 설명해 주세요.")
])

@router.post("/batch") # /ask/batch
def get_answer(info:Dict[str,Any]): # post 로 받을땐 단일 변수로 받을 수 없다.(dict 또는 class)
    # 파이프라인 조립 LCEL(LangChain Expression Language)
    chain = prompt | model | StrOutputParser()
    # 추론 실행
    query = info['q']
    result = chain.invoke({"topic":query})
    return {"msg":result}
```
#### [08_ollama > main.py]
```
from fastapi import FastAPI
from starlette.middleware.cors import CORSMiddleware
from starlette.responses import RedirectResponse
from starlette.staticfiles import StaticFiles

import ollama_router

app = FastAPI()

app.add_middleware(CORSMiddleware,allow_origins=["*"], allow_methods=["*"])
app.mount("/view",StaticFiles(directory="view"))

@app.get("/")
def main():
    return RedirectResponse("/view/index.html")

#router 등록
app.include_router(ollama_router.router)
```
#### GET은 매개변수로, POST는 Dict(또는 class)로
- GET은 데이터가 주소(쿼리스트링)에 실려 오기 때문에 'msg:str' 처럼 하나씩 받을 수 있다.
- POST는 데이터가 요청 body에 JSON으로 실려 온다. 그래서 JSON 전체를 'Dict'나 'class(Pydantic 모델)'로 받아야 한다.
```
POST /ask/batch
body : {"q": "RAG"}

→ info = {"q": "RAG"}
→ info['q'] = "RAG"
```

#### 파이프라인 흐름
```
{"topic": "RAG"}
      ↓ prompt            ← system + user 메시지 완성
      ↓ model             ← Ollama(exaone3.5) 가 답변 생성
      ↓ StrOutputParser   ← AIMessage 객체에서 글자만 꺼냄
"RAG는 검색 증강 생성으로..."
```

----------------------
### DB 연결 (SQLAlchemy)
#### [09_db_conn > requirements.txt]
```
# uv pip install -r requirements.txt
uvicorn
fastapi

# DBEAVER 처럼 DB 에 연결해 주고 쿼리문을 실행하고, 결과를 보여주는 라이브러리
pymysql
sqlalchemy
```
#### [09_db_conn > main.py]
```
from fastapi import FastAPI
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

app = FastAPI()

@app.get("/db/conn")
def db_conn():
    msg = 'DB 접속에 실패 했습니다.'
    conn = None
    try:
        # 1. 접속정보(위치,아이디,비밀번호,사용할database)
        url = 'mysql+pymysql://아이디:비밀번호@서버주소:3306/mydb'
        # 2. 엔진생성(매니저에게 금고를 달라고 요청)
        engine = create_engine(url)
        # 3. 세션(커넥션)생성(매니저가 금고를 가져옴)
        session = sessionmaker(bind=engine)
        conn = session()
        msg = 'DB 접속에 성공 했습니다.'
    except Exception as e:
        print(e)
    finally:
        # 4. 다 사용 후 반납(매니저에게 개인금고를 반납)
        if conn is not None:
            conn.close()
    return {"msg":msg}
```
#### 접속 URL 읽는 법
```
mysql+pymysql://아이디:비밀번호@서버주소:3306/mydb
└─DB─┘└드라이버┘ └─── 계정 ───┘└─ host ─┘└port┘└DB명┘
```
#### 엔진, 세션 비유 (은행 금고)
|코드|비유|
|---|---|
|create_engine|은행(DB)과 연결된 매니저|
|sessionmaker|금고를 꺼내주는 방법을 정해둔 것|
|session()|내가 쓸 개인 금고(커넥션) 하나|
|conn.close()|다 쓴 금고 반납|

- 커넥션은 개수가 정해져 있는 자원이라 다 쓰면 꼭 반납('close')해야 한다. 그래서 'finally'에 넣는다.

----------------------
### 회원가입 / 로그인 (bcrypt + JWT)
지금까지 배운 걸 모아서 회원가입, 아이디 중복확인, 로그인, 로그인 검증까지 만든다.
#### [10_member_join > requirements.txt]
```
uvicorn
fastapi
pymysql
sqlalchemy

# 암호화
bcrypt
pyjwt
```
#### [10_member_join > db.py]
```
# DB 연결 및 커넥션 생성
from urllib.parse import quote_plus

from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

# 1. 접속 정보 준비
id = '아이디'
# 비밀번호에 @가 들어가 있으면 host 앞의 @ 와 혼동이 생긴다.
pw = quote_plus('비밀번호') # @ 같은 특수문자를 '' 처럼 문자열로 취급하게 함
# my@pw@localhost:3306 -> 'my@pw'@localhost:3306 (비밀번호의 @ 를 주소의 @ 로 착각한다)
host = '서버주소'
port = 3306
database = 'mydb'
url = f'mysql+pymysql://{id}:{pw}@{host}:{port}/{database}'

# 2. 엔진 생성
# echo=True : 내가 전송하는 쿼리 로그 출력
engine = create_engine(url=url,echo=True)

# 3. 세션 준비
session = sessionmaker(bind=engine)

# 4. 세션을 사용자에게 전달
def get_conn():
    return session() # 이 함수를 실행하면 커넥션을 뱉어낸다.

"""
CREATE TABLE member(
    id VARCHAR(50) PRIMARY KEY,
    pw VARCHAR(100),      -- 해시값이 길기 때문에 넉넉하게
    name VARCHAR(20),
    age INT(3),
    gender VARCHAR(4),
    email VARCHAR(50)
);
"""
```
#### [10_member_join > bcrypt_utils.py]
```
import datetime
import secrets
from typing import Any, Dict

import bcrypt
import jwt

# Hash 암호화
def encode_pass(plain:str) -> str:
    # 1. 문자열을 byte 형태로 변환
    plain_bytes = plain.encode('utf-8')
    # 2. 해시 암호화 진행
    # salt 값 : 같은 입력을 하여도 결과값이 다르게 나오게 하는 하나의 값
    enc_bytes = bcrypt.hashpw(plain_bytes,bcrypt.gensalt())
    # 3. 문자형태로 변경(DB 에 저장하기 위해)
    return enc_bytes.decode('utf-8')

# 암호화 확인
def matches(plain:str,hash:str) -> bool:
    # byte 형태로 넣어줘야 한다.
    return bcrypt.checkpw(plain.encode("utf-8"),hash.encode("utf-8"))

# JWT
# 비밀키, 알고리즘종류,유지시간
SECRET_KEY = secrets.token_hex(32) # 서버가 켜질 때마다 새로 만들어진다.
ALGORITHM = "HS256"
TOKEN_EXPIRE_MIN = 30

def get_token(data:dict[str,Any]) -> str:
    """
    특정한 내용을 넣으면 토큰으로 생성
    :param data: 토큰에 저장할 내용
    :return: 토큰 문자열
    """
    # 내용에는 토큰 수명도 추가해야 한다.
    expire_time = datetime.datetime.now() + datetime.timedelta(minutes=TOKEN_EXPIRE_MIN)
    data.update({'exp':expire_time})
    # jwt.encode(내용,비밀키,알고리즘)
    return jwt.encode(data,SECRET_KEY,algorithm=ALGORITHM)

def verify_token(token:str) -> Dict[str,Any]:
    """
    토큰 문자열을 넣으면 토큰에 저장된 데이터를 반환
    :param token: 토큰 문자열
    :return: 토큰의 내용이 담긴 Dict
    """
    payload = None
    try:
        payload = jwt.decode(token,SECRET_KEY,algorithms=ALGORITHM)
    except Exception as e: # 비밀키가 틀렸거나, 토큰 시간이 만료된 경우
        print(e)
    return payload
```
#### [10_member_join > main.py]
```
import logging
from typing import Dict, Any

from fastapi import FastAPI
from sqlalchemy import text
from starlette.requests import Request
from starlette.responses import RedirectResponse
from starlette.staticfiles import StaticFiles

from bcrypt_utils import encode_pass, matches, get_token, verify_token
from db import get_conn

app = FastAPI()
app.mount("/view", StaticFiles(directory="view"))

# logger 설정
logging.basicConfig(
    level=logging.INFO,
    format='%(levelname)s:     [%(name)s] %(message)s - %(asctime)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)
logger = logging.getLogger(__name__)

@app.get("/")
def main():
    return RedirectResponse("/view/login.html")

# 1. 아이디 중복 확인
@app.get("/overlay")
def overlay(id:str):
    cnt = 1
    # connection - DB를 사용할수 있는 객체(금고)
    conn = get_conn()
    # query 문 준비 (:id 자리에 값이 들어간다)
    sql = text('SELECT COUNT(id) AS cnt FROM member WHERE id = :id')
    # query 문 실행
    # mappings() : 결과를 dict 처럼 컬럼명으로 꺼낼 수 있게 한다.
    # fetchone() : 결과 중 한 줄만 가져온다.
    result = conn.execute(sql,{'id':id}).mappings().fetchone()
    logger.info(f'result : {result}')
    cnt = result['cnt'] # 0 이면 사용 가능, 1 이면 이미 있는 아이디
    # 사용한 connection 닫아주기
    conn.close()
    return {"use":cnt}

# 2. 회원가입
@app.post("/join")
def join(info:Dict[str,Any]): # POST 방식은 파라메터를 Dict 또는 class 로 받아야 한다.
    logger.info(f'info={info}')
    conn = get_conn()
    row = 0

    # pw 를 암호화 하여 넣어줘야 한다.
    info['pw'] = encode_pass(info['pw'])

    # 쿼리문 준비
    sql = text("""INSERT INTO member(id,pw,name,age,gender,email)
                VALUES(:id,:pw,:name,:age,:gender,:email)""")
    try:
        result = conn.execute(sql,info) # 실행 (dict 의 키와 :이름 이 맞춰서 들어간다)
        # 결과확인(쿼리 실행 결과를 담은 객체)
        row = result.rowcount # 영향을 받은 행의 수
        if row > 0:
            conn.commit()   # 실제 DB 에 반영
    except Exception as e:
        logger.error(e)
        conn.rollback()     # 실패하면 되돌린다.
    finally:
        conn.close() # DB 접속 종료
    return {'row':row}

# 3. 로그인
@app.post("/login")
def login(info:Dict[str,str], req:Request):
    json = {'success':False, 'token':''}
    # 1. 입력받은 id 를 통해 pw 가져옴
    conn = get_conn()
    sql = text("SELECT pw FROM member WHERE id = :id")

    try:
        # 2. 입력받은 pw 와 가져온 pw(해시) 를 비교
        result = conn.execute(sql,{"id":info['id']}).mappings().fetchone()
        success = matches(info['pw'],result['pw'])
        # 3. True 일 경우 로그인 성공 -> 토큰 발급
        if success:
            token = get_token({"id":info["id"],"ip":req.client.host})
            json.update({'success':success,'token':token})
    except Exception as e:
        logger.error(e)
    finally:
        conn.close()

    return json

# 4. 로그인한 사람만 볼 수 있는 페이지
@app.get("/list/{page}")
def list_page(page:int, req:Request):
    login_id = req.query_params.get("id")
    client_ip = req.client.host
    token = req.headers.get("Authorization") # 헤더에 담겨온 토큰
    msg = "로그인이 필요한 서비스 입니다."

    try:
        payload = verify_token(token)
        if payload is not None:
            # 토큰 안의 id, ip 가 지금 요청한 사람과 같은지 확인
            if payload.get("id") == login_id and payload.get("ip") == client_ip:
                msg = "로그인된 회원이 맞습니다. 계속 진행"
        else:
            msg = "토큰 정보가 일치하지 않습니다."

    except Exception as e:
        logger.error(e) # 비밀키가 변경되거나 토큰 만료시간이 지났을때
        msg = "토큰이 만료 되었습니다. 다시 로그인을 해 주세요."

    return {"msg":msg}
```
#### [10_member_join > view > login.html] (script 부분)
```
sessionStorage.clear(); // 로그인 페이지에 오면 기존 로그인 정보 삭제
async function login(){
    let param = {
        'id' : $('input[name="id"]').val(),
        'pw' : $('input[name="pw"]').val()
    };
    // POST 는 두번째 인자로 보낼 데이터(JSON)를 넣는다.
    let {data} = await axios.post('/login',param);
    if(data.success == true){
        alert('로그인에 성공 했습니다.');
        // 브라우저에 id 와 token 을 저장해둔다. (탭을 닫으면 사라짐)
        sessionStorage.setItem("id",param.id)
        sessionStorage.setItem("token",data.token);
        location.href = '/view/list.html';
    }else{
        alert('아이디 또는 비밀번호를 확인 하세요');
    }
}
```
#### [10_member_join > view > list.html] (script 부분)
```
const id = sessionStorage.getItem("id");
const token = sessionStorage.getItem("token");
// 요청할 때마다 헤더의 Authorization 에 토큰을 담아 보낸다.
axios.get(`/list/1?id=${id}`,{headers:{Authorization:token}})
    .then(({data})=> console.log(data));
```

#### 비밀번호는 왜 해시로 저장하나?
- DB가 털렸을 때 비밀번호가 그대로 보이면 안 된다.
- 해시는 한 방향으로만 바꿀 수 있어서 결과값을 보고 원래 비밀번호를 알아낼 수 없다.
- bcrypt는 salt를 섞기 때문에 같은 '1234'를 넣어도 매번 다른 결과가 나온다.
```
encode_pass('1234') → $2b$12$Kx8...aQ1   
encode_pass('1234') → $2b$12$P3m...Zr7   ← 같은 입력인데 결과가 다름
```
- 그래서 로그인할 때는 '다시 해시해서 같은지 비교'하지 않고 'checkpw()'로 확인해야 한다. 해시값 안에 salt 정보가 들어 있어서 checkpw가 알아서 비교해준다.

#### SQL에 값을 직접 붙이지 않는 이유
```
# 위험한 방식
sql = f"SELECT pw FROM member WHERE id = '{id}'"

# 안전한 방식
sql = text("SELECT pw FROM member WHERE id = :id")
conn.execute(sql, {"id": id})
```
- 문자열로 바로 붙이면 사용자가 아이디에 SQL 문을 넣어서 DB를 조작할 수 있다. (SQL Injection)
- ':id' 처럼 자리만 만들어두면 SQLAlchemy가 값을 안전하게 넣어준다.

#### commit과 rollback
- INSERT, UPDATE, DELETE는 'commit()'을 해야 실제 DB에 반영된다.
- 중간에 에러가 나면 'rollback()'으로 작업 전 상태로 되돌린다.
- SELECT는 데이터를 바꾸지 않기 때문에 commit이 필요 없다.

#### JWT(Json Web Token)란?
로그인에 성공한 사람에게 주는 '출입증'이다. 다음 요청부터는 아이디/비밀번호 대신 이 토큰을 보여주면 된다.
```
eyJhbGciOiJIUzI1NiJ9 . eyJpZCI6ImFkbWluIiwiZXhwIjoxNzU3...} . SflKxwRJSMeKKF2QT4f...
└──── Header ────┘   └────────── Payload ──────────┘   └──── Signature ────┘
   알고리즘 정보             저장한 내용 (id, ip, exp)          비밀키로 만든 서명
```
- Payload는 암호화가 아니라 인코딩이라 누구나 열어볼 수 있다. 그래서 비밀번호 같은 민감한 정보는 넣으면 안 된다.
- 대신 Signature가 있어서 내용을 몰래 바꾸면 검증('jwt.decode')에서 실패한다.
- 'exp'(만료시간)가 지나도 검증에 실패한다.
- 이 코드에서는 'SECRET_KEY'를 서버가 켜질 때마다 새로 만들기 때문에, 서버를 재시작하면 기존 토큰은 전부 무효가 된다.

#### 로그인 전체 흐름
```
[login.html]                         [FastAPI]                        [DB]
  id, pw 입력 ── POST /login ──→  id 로 pw(해시) 조회 ──────────→  member
                                   checkpw 로 비교
              ←── token 발급 ───  성공하면 JWT 생성 (id, ip, exp)
  sessionStorage 에 저장

[list.html]
  헤더에 token ── GET /list/1 ──→  verify_token 으로 검증
                                   토큰의 id, ip == 요청한 id, ip ?
              ←── 결과 메시지 ───
```
