---
title: "22. RAG 2"
date: 2026-10-05
draft: false
tags: ["rag", "fastapi", "langchain"]
categories: ["STUDY"]
summary: "이어드림2026 서비스 개발 수업 정리"
weight: 22
---
## RAG 웹 서비스
### 전체 흐름
21번에서 본 ChromaDB 저장, 검색, RAG 체인을 FastAPI 웹 서비스로 묶는다.

과목명과 PDF를 올리면 ChromaDB에 저장하고, 채팅 화면에서 과목을 골라 질문하면 그 과목 문서에서만 찾아 답한다.
```
[index.html] 과목명 + PDF ─→ /upload ─→ 파일 저장 → 텍스트 추출 → 청킹 → ChromaDB
                                                                       │ (subject 메타데이터)
[chat.html]  과목 + 질문 ──→ /ask/chat ─→ retriever(filter=subject) ──┘
                                              ↓
                                   prompt | model → 스트리밍 답변
```
|파일|역할|
|---|---|
|main.py|라우터 (페이지 이동, 업로드, 질문)|
|service/file_service.py|업로드 파일을 upload 폴더에 저장|
|service/rag_service.py|PDF → 청킹 → ChromaDB 저장, 검색기 생성|
|service/llm_service.py|검색기 + 프롬프트 + 모델 체인 실행|

----------------------
### 라우터
#### [04_web_service > main.py]
```
import logging
from typing import List, Dict

from fastapi import FastAPI, UploadFile, Form, File
from starlette.middleware.cors import CORSMiddleware
from starlette.responses import RedirectResponse, StreamingResponse
from starlette.staticfiles import StaticFiles

from service.file_service import file_upload
from service.llm_service import get_answer
from service.rag_service import add_data, search_obj

app = FastAPI()
app.mount("/view", StaticFiles(directory="view")) # html 파일을 /view 경로로 제공
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"])

# print 대신 logging 사용 - 레벨, 이름, 시간까지 같이 찍힌다.
logging.basicConfig(
    level=logging.INFO,
    format="%(levelname)s:     [%(name)s] %(message)s - %(asctime)s",
    datefmt="%Y-%m-%d %H:%M:%S"
)
logger = logging.getLogger(__name__)

@app.get("/")
def main():
    return RedirectResponse("/view/index.html")

# 파일과 문자열 파라메터가 섞여서 들어올 때
# 문자열은 Form(...), 파일은 File() 로 받는다. (python-multipart 설치 필요)
@app.post("/upload")
def upload(subject:str = Form(...), files:List[UploadFile] = File([])):
    file_list = []
    for file in files:
        success = file_upload(file)       # 1. 파일 업로드
        if success:                       # 2. 성공하면
            file_list.append(file.filename)
            add_data(subject, file.filename) # 3. 파일 내용을 chromadb 에 저장
    return {'upload':file_list}

@app.post('/ask/chat')
def ask_chat(info:Dict[str,str]):
    q = info['q']
    subject = info['subject']
    ret = search_obj(subject) # 과목으로 필터링된 검색기
    # 검색기와 질문을 랭체인으로 조립해서 스트리밍으로 돌려준다.
    return StreamingResponse(get_answer(q,ret),media_type='text/plain')
```
- 'Form(...)'의 '...'은 필수값이라는 뜻이다.
- JSON body('Dict')와 파일(Form)은 같이 받을 수 없다. 파일이 있으면 나머지 값도 Form으로 받아야 한다.

----------------------
### 파일 저장
#### [04_web_service > service > file_service.py]
```
import os.path
import shutil
from fastapi import UploadFile

FILE_PATH = './upload'

# 폴더가 없으면 만든다.
if not os.path.exists(FILE_PATH):
    os.makedirs(FILE_PATH)

def file_upload(file:UploadFile) -> bool:
    success = False
    path = f'{FILE_PATH}/{file.filename}'
    try:
        with open(path,'wb') as file_obj:          # wb : 바이너리 쓰기
            shutil.copyfileobj(file.file,file_obj) # 업로드 파일 -> 저장 파일로 복사
            success = True
    except Exception as e:
        print(e)
        if os.path.exists(path):  # 쓰다 만 파일이 남아있으면 삭제
            os.remove(path)
    return success
```

----------------------
### ChromaDB 저장과 검색기
#### [04_web_service > service > rag_service.py]
```
import chromadb
from PyPDF2 import PdfReader
from langchain_chroma import Chroma
from langchain_core.documents import Document
from langchain_ollama import OllamaEmbeddings
from langchain_text_splitters import RecursiveCharacterTextSplitter

# 임베딩 함수 설정
embed_fn = OllamaEmbeddings(base_url="http://localhost:11434",model="nomic-embed-text:latest")

# chromadb 설정 + 컬렉션 설정
client = chromadb.PersistentClient(path='./store')
store = Chroma(client=client, collection_name='lecture', embedding_function=embed_fn)

def add_data(subject:str,filename:str):
    # 1. PDF 페이지별로 텍스트 추출
    reader = PdfReader(f'upload/{filename}')
    text = ''
    for page in reader.pages:
        text += page.extract_text()

    # 2. 청킹 기준 정의 (150자씩, 30자 겹치게)
    splitter = RecursiveCharacterTextSplitter(chunk_size=150, chunk_overlap=30, length_function=len)

    # 3. 청크마다 과목명을 metadata 로 붙여서 저장
    docs = []
    for chunk in splitter.split_text(text):
        docs.append(Document(page_content=chunk,metadata={'subject':subject}))
    store.add_documents(docs)
    print(f'저장된 데이터 수 : {len(store.get()["ids"])}')

def search_obj(subject:str):
    # k : 가져올 문서 수, filter : 해당 과목 문서에서만 검색
    return store.as_retriever(search_kwargs={'k':5,'filter':{'subject':subject}})
```
- 21번에서 본 where 조건을 LangChain 검색기에서는 'filter'로 준다.
- 과목을 metadata로 구분하기 때문에 컬렉션 하나에 여러 과목을 같이 저장할 수 있다.

----------------------
### LLM 체인
#### [04_web_service > service > llm_service.py]
```
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_ollama import ChatOllama

model = ChatOllama(base_url='http://localhost:11434',model="gemma4:e4b", temperature=0.2)

prompt = ChatPromptTemplate.from_template("""
    [질문]의 내용을 아래 [참고문서]의 내용만으로 알기쉽게 설명해 주세요.
    [참고문서] 에 없는 내용은 "참고문서에 없는 내용은 답변이 어렵습니다." 라고 대답하세요.
    [참고문서]
    {context}
    [질문]
    {query}
""")

def get_answer(query:str, search):
    # query   : 들어온 질문을 그대로 전달
    # context : 같은 질문으로 검색기를 실행한 결과(문서 5개)
    chain = {'query':RunnablePassthrough(),'context':search}|prompt|model|StrOutputParser()
    for chunk in chain.stream(query):
        yield chunk
```
- 검색기를 함수 인자로 받기 때문에 과목이 바뀌어도 체인 코드는 그대로 쓴다.

----------------------
### 화면
과목 목록은 서버가 아니라 브라우저의 localStorage에 저장한다.
#### [04_web_service > view > index.html] (업로드 부분)
```
async function regist(){
    const formData = new FormData(); // 파일 + 문자열을 같이 보내는 객체
    let subject = $('#subject').val();

    // 과목명을 localStorage 에 저장 (문자열만 저장되므로 JSON 으로 변환)
    let list = getList();
    list.push(subject);
    localStorage.setItem('subjects',JSON.stringify(list));

    formData.append('subject',subject);       // 서버의 Form 이름과 같아야 한다.
    for (let f of $('#files')[0].files){
        formData.append('files',f);           // 같은 이름으로 여러 개 넣으면 List 로 받는다.
    }
    const {data} = await axios.post('/upload',formData);
    alert(data.upload+' 파일이 RAG에 등록 되었습니다.')
}

function getList(){
    return localStorage.getItem('subjects') == null ?
        [] : JSON.parse(localStorage.getItem('subjects'));
}
```
#### [04_web_service > view > chat.html] (질문 부분)
```
// 저장된 과목으로 select 박스 채우기 (없으면 빈 배열)
let list = JSON.parse(localStorage.getItem('subjects') || '[]');
for(let item of list){
    $('#subject').append(`<option value="${item}">${item}</option>`);
}

const {data} = await axios({
    method: 'post',
    url:'/ask/chat',
    data: {q:inputBox.value, subject: $('#subject').val()}, // 질문 + 과목
    responseType: 'stream',
    adapter: 'fetch'
});
// 이후 reader.read() 로 조각을 받아 md.render() 하는 부분은 18번과 같다.
```

----------------------
## 코드 생성 & 실행
### 흐름
LLM에게 데이터 분석 '코드'를 짜게 하고, 그 코드를 실제로 실행해서 결과를 받는다.
```
질문 → [prompt | llm] → 답변(설명 + ```python 코드```) → [코드만 추출] → [exec 실행] → 출력 결과
```
- LLM은 계산을 틀리기 쉽지만, 코드를 짜게 해서 pandas로 계산하면 정확한 값을 얻는다.

----------------------
### print 결과 받기
#### [05_code_exec > 01_print.py]
```
import contextlib
import io
import pandas as pd
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_ollama import ChatOllama

llm = ChatOllama(model='gemma4:e4b')

# 1. 데이터 불러오기 - 모델에게는 데이터 대신 '컬럼 이름'만 알려준다.
df_inkjet = pd.read_csv('data/InkjetDB_preprocessing.csv',index_col=0)
columns = ",".join(df_inkjet.columns)

# 2. 프롬프트
system_prompt = f"""
    당신은 주어진 데이터를 분석하는 데이터 분석가 입니다.
    주어진 DataFrame 으로 질문에 답할수 있는 정보를 출력하는 파이썬 코드를 작성하세요
    DataFrame 이름은 df_inkjet 이며, 다음과 같은 컬럼들이 있습니다.
    컬럼들 : {columns}
    데이터는 이미 로드되어 있으므로 데이터 로드 코드는 생략하세요.
"""
# 메시지 리스트 안의 개별 메시지는 (역할, 내용) 튜플 형태
msg_list = [
    ("system",system_prompt), # SystemMessage
    ("human","{question}")    # HumanMessage
]
prompt = ChatPromptTemplate.from_messages(msg_list)
code_gen_chain = {"question":RunnablePassthrough()}|prompt|llm|StrOutputParser()

# 3. 대답에서 코드만 추출
def python_code_parser(text:str):
    # ```python -> ``` 로 바꾼 뒤 ``` 기준으로 자르면 [설명, 코드, 설명]
    code_list = text.replace("```python","```").strip().split("```")
    if len(code_list) == 1:  # ``` 가 없으면 전체를 코드로 본다.
        return code_list[0]
    return code_list[1]

# 일반 함수도 | 로 체인에 이을 수 있다.
code_extract_chain = code_gen_chain|python_code_parser

# 4. 추출한 코드 실행 -> print 된 내용을 문자열로 받아서 반환
def run_code(input_code:str):
    output = io.StringIO() # 메모리 안의 문자열 파일
    try:
        # with 블록 안에서 print 되는 내용은 화면 대신 output 으로 간다.
        with contextlib.redirect_stdout(output):
            # exec(코드, 코드 안에서 쓸 변수)
            exec(input_code,{'df_inkjet':df_inkjet})
    except Exception as e:
        print(f'Error : {e}',file=output) # 에러도 결과로 돌려준다.
    return output.getvalue()

code_exec_chain = code_extract_chain | run_code
print(code_exec_chain.invoke("Velocity가 가장 큰 데이터를 찾고 싶어"))
```
|도구|역할|
|---|---|
|exec(code, dict)|문자열을 파이썬 코드로 실행, dict 로 변수 전달|
|io.StringIO()|파일처럼 쓸 수 있는 메모리 문자열|
|contextlib.redirect_stdout()|print 출력을 다른 곳으로 돌림|

----------------------
### 그래프 그리기
#### [05_code_exec > 02_graph.py]
01번과 구조는 같고 프롬프트만 바꾼다.
```
system_prompt = f"""
    주어진 DataFrame 으로 요청에 맞는 그래프를 그리는 파이썬 코드를 작성하세요.
    DataFrame 이름은 df_inkjet 이며, 다음과 같은 컬럼들이 있습니다.
    컬럼들 : {columns}
    1. 데이터는 이미 로드되어 있으므로 데이터 로드 코드는 생략
    2. 레이블과 타이틀은 모두 영문으로만 표기   # matplotlib 은 기본 폰트에 한글이 없다.
    3. matplotlib 라이브러리 사용할 것
"""

print(code_exec_chain.invoke(
    "데이터를 파악 할 수 있는 분포표를 그려줘, 그리고 plot.png 파일로 저장해줘"))
```
- 그래프는 print 결과가 없으니 파일로 저장하라고 요청한다.
- exec는 LLM이 만든 코드를 그대로 실행하기 때문에 파일 삭제 같은 위험한 코드도 실행될 수 있다. 실습용으로만 쓰고 실제 서비스는 격리된 환경(샌드박스)에서 실행해야 한다.
