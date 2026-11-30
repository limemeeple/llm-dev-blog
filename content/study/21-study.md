---
title: "21. RAG 1"
date: 2026-10-01
draft: false
tags: ["rag", "chromadb", "embedding"]
categories: ["STUDY"]
summary: "이어드림2026 서비스 개발 수업 정리"
weight: 21
---
### RAG란?
LLM은 학습한 내용만 알고 있다. 내 PDF, 회사 문서, 강의 자료 같은 건 모른다.

RAG(Retrieval-Augmented Generation)는 질문과 관련된 내용을 내 문서에서 먼저 **검색(Retrieval)**하고, 그 내용을 프롬프트에 같이 넣어서 LLM이 **답변을 생성(Generation)**하게 하는 방법이다.
```
[저장]  문서 → 청크로 자르기 → 임베딩(벡터화) → 벡터 DB 저장
[검색]  질문 → 임베딩 → 비슷한 청크 n개 검색
[생성]  질문 + 검색된 청크 → 프롬프트 → LLM → 답변
```

|용어|의미|
|---|---|
|임베딩(Embedding)|문장을 의미를 담은 숫자 배열(벡터)로 바꾸는 것|
|벡터 DB|벡터를 저장하고 '의미가 비슷한' 데이터를 찾아주는 DB (ChromaDB)|
|청크(Chunk)|긴 문서를 잘라 놓은 조각|
|distance|질문과 문서 사이의 거리. 작을수록 비슷하다|

----------------------
### ChromaDB 시작
#### [01_start > 01_start.py]
```
# uv pip install chromadb
import chromadb

# 1. 클라이언트 생성 - path 폴더에 데이터를 파일로 저장한다.
client = chromadb.PersistentClient(path="./my_db")

# 2. 컬렉션 생성 - collection 은 SQL 의 테이블과 비슷한 개념
# get_or_create_collection : 있으면 가져오고, 없으면 만든다.
coll = client.get_or_create_collection(name="my_collection")

# 3. 데이터 추가 - 입력할 때 자동으로 벡터화된다.
# 기본 임베딩 모델(all-MiniLM-L6-v2)을 허깅페이스에서 자동으로 받아온다.
coll.add(
    documents=[
        "RAG는 외부 데이터를 참조하여 답변을 생성하는 기술 입니다.",
        "벡터 DB는 의미적 유사도를 바탕으로 데이터를 검색 합니다.",
        "파이썬은 데이터과학과 AI 분야에서 널리 쓰이는 언어 입니다."
    ],
    ids=["id1","id2","id3"] # 데이터마다 고유한 id 가 필요하다.
)

# 4. 검색 - 질문과 의미가 가까운 2개를 가져온다.
results = coll.query(query_texts=["RAG 는 무엇 인가요?"], n_results=2)

# 질문을 리스트로 여러 개 보낼 수 있어서 결과도 [질문별][결과] 2중 리스트이다.
for doc in results['documents'][0]:
    print(f'doc : {doc}')
```
- 'RAG'라는 단어가 정확히 일치하지 않아도 의미가 비슷하면 찾아준다. SQL의 LIKE 검색과 다른 점이다.

----------------------
### CRUD
#### [01_start > 02_CRUD.py]
```
coll = client.get_or_create_collection('user_guide')

# 추가 - metadatas : 문서에 붙이는 부가 정보 (나중에 필터링에 사용)
coll.add(
    documents=[
        "로그인 하려면 우측 상단 버튼을 누르세요",
        "비밀번호를 잊으셨나요? 이메일 인증을 진행 하세요.",
        "환경설정에서 다크모드를 지원합니다."
    ],
    ids=["doc1","doc2","doc3"],
    metadatas=[
        {"category":"auth","importance":1},
        {"category":"auth","importance":2},
        {"category":"settings","importance":1},
    ]
)

# 1. id 로 가져오기 (검색 X, 그대로 꺼냄)
results = coll.get(ids=["doc1"])

# 2. 의미로 검색하기
results = coll.query(query_texts=["비밀번호 찾기"], n_results=1)
print(f"{results['documents']} / {results['distances']}")

# 3. 수정 - id 로 찾아서 문서와 메타데이터를 바꾼다. (다시 벡터화된다)
coll.update(
    ids=["doc1"],
    documents=["로그인 방법 : 우측 상단 '로그인' 버튼 클릭 후 아이디 입력"],
    metadatas=[{"category":"auth","importance":3}])

# 4. 삭제
coll.delete(ids=["doc3"])
print(coll.get()) # 조건 없이 get() 하면 전체 조회
```

|메서드|역할|
|---|---|
|add|추가 (같은 id 가 있으면 무시됨)|
|upsert|있으면 수정, 없으면 추가|
|get|id 나 조건으로 그대로 가져오기|
|query|의미가 비슷한 데이터 검색|
|update / delete|수정 / 삭제|

----------------------
### 메타데이터 필터 (where)
메타데이터로 먼저 걸러낸 뒤, 그 안에서 의미가 가까운 n개를 찾는다.
#### [01_start > 04_where.py]
```
coll = client.get_or_create_collection(name="study")

# upsert 로 한 개씩 넣을 수도 있다.
coll.upsert(documents=["파이썬 완벽 가이드"],
            metadatas=[{"lang":"python","year":2024,"official":True}], ids=["id1"])
coll.upsert(documents=["자바 성능 최적화"],
            metadatas=[{"lang":"java","year":2022,"official":False}], ids=["id2"])
coll.upsert(documents=["리액트 기초 실습"],
            metadatas=[{"lang":"javascript","year":2023,"official":True}], ids=["id3"])

# 단일 조건 - 2023년 이후 자료만
res = coll.query(query_texts=['공부할 자료'], n_results=2,
                 where={"year":{"$gte":2023}})

# AND - 공식 문서이면서 python
res = coll.query(query_texts=['참고문서'], n_results=2,
    where={"$and":[
        {"official":{"$eq":True}},
        {"lang":{"$eq":"python"}}
    ]})

# OR - 비공식이거나 java
res = coll.query(query_texts=['참고문서'], n_results=2,
    where={"$or":[
        {"official":{"$eq":False}},
        {"lang":{"$eq":"java"}}
    ]})
print(f"doc : {res['documents']}")
```

|연산자|의미|
|---|---|
|$eq / $ne|같다 / 다르다|
|$gt / $gte|크다 / 크거나 같다|
|$lt / $lte|작다 / 작거나 같다|
|$in / $nin|리스트 안에 있다 / 없다|
|$and / $or|조건 묶기 (리스트로 전달)|

----------------------
### PDF 저장 + 검색 + 답변
소설 '운수 좋은 날' PDF를 벡터 DB에 넣고, 질문하면 관련 부분을 찾아서 LLM이 답하게 한다.
#### [02_pdf_store > 01_novel_pdf.py]
```
import chromadb
import tiktoken
import ollama
from PyPDF2 import PdfReader
from chromadb.utils import embedding_functions
from langchain_text_splitters import RecursiveCharacterTextSplitter

# 1. 임베딩 함수 지정 - 기본 모델 대신 Ollama 의 임베딩 모델을 사용
ollama_ef = embedding_functions.OllamaEmbeddingFunction(
    url="http://localhost:11434",
    model_name="nomic-embed-text:latest"
)

# 2. 컬렉션을 만들 때 임베딩 함수를 지정
client = chromadb.PersistentClient(path="./store")
coll = client.get_or_create_collection(name="novel", embedding_function=ollama_ef)

# 3. 토크나이저 - 글자 수가 아니라 '토큰 수'로 길이를 잰다.
tokenizer = tiktoken.get_encoding("cl100k_base") # cl100k_base 규칙으로 쪼개는 토크나이저

def my_tokenizer(text:str) -> int:
    text = text.strip()
    if len(text) < 2: # 2글자 미만은 0 으로 처리
        return 0
    return len(tokenizer.encode(text)) # 토큰 개수 반환

# 4. 저장
def insert_data(path:str) -> None:
    # PDF 를 한 페이지씩 꺼내서 텍스트를 이어 붙인다.
    reader = PdfReader(path)
    text = ''
    for page in reader.pages:
        text += page.extract_text()

    # 통째로 넣을 수 없으니 잘라준다. (chunking)
    text_spliter = RecursiveCharacterTextSplitter(
        chunk_size=800,               # 청크 최대 크기
        chunk_overlap=50,             # 앞뒤 문맥이 끊기지 않도록 겹치는 크기
        length_function=my_tokenizer, # 길이를 재는 함수
    )
    chunks = text_spliter.split_text(text)
    ids = [f"idx_{i}" for i in range(len(chunks))]
    coll.upsert(documents=chunks, ids=ids)

# insert_data('data/운수좋은날.pdf') # 처음 한 번만 실행

# 5. 검색 + 답변
def search_data(query:str) -> None:
    results = coll.query(query_texts=[query], n_results=5)
    # 검색된 청크 5개를 줄바꿈 두 번으로 이어서 하나의 텍스트로 만든다.
    context = "\n\n".join(results['documents'][0])

    prompt = f"""
    당신은 소설 분석 전문가 입니다. 제공된 [소설 본문 발췌]를 바탕으로 [질문]에 답하세요.
    [소설 본문 발췌]
    {context}
    [질문]
    {query}
    """
    resp = ollama.generate(
        model='gemma4:e4b',
        prompt=prompt,
        stream=True,
        options={
            "num_predict":-1, # 출력 토큰 수 (-1 : 무제한)
            "num_ctx":8192    # 입력+출력을 합친 컨텍스트 크기
        }
    )
    for chunk in resp:
        print(chunk['response'], end="", flush=True)
        if chunk.get('done'): # 마지막 조각에 중지 이유가 담겨 온다.
            print(f"\n중지이유 : {chunk.get('done_reason')}")

search_data(input('소설 운수 좋은 날에 대한 질문을 해 주세요\n'))
```
- 'num_ctx'가 작으면 검색된 context가 잘려서 들어간다. 청크 크기 × 개수 + 질문 + 답변이 들어갈 만큼 잡아줘야 한다.

#### chunk_size와 chunk_overlap
```
chunk_size=10, chunk_overlap=3 일 때
[가나다라마바사아자차]
              [아자차카타파하...]
               ↑ 겹치는 부분 (문장이 중간에 끊겨도 앞뒤 문맥 유지)
```

| |청크가 작으면|청크가 크면|
|---|---|---|
|검색|정확하게 찾음|관련 없는 내용이 섞임|
|문맥|앞뒤 내용이 부족|문맥이 풍부|
|토큰|적게 사용|많이 사용|

----------------------
### 메타데이터로 과목 나누기
강의 PDF 여러 개(pandas, scikit_learn, FASTAPI)를 한 컬렉션에 넣고, 과목을 메타데이터로 구분한다.
#### [02_pdf_store > 02_test.py]
```
coll = client.get_or_create_collection(name="lecture", embedding_function=ollama_ef)

def insert_data(path:str) -> None:
    # 'data/pandas.pdf' -> 'pandas' (파일명에서 확장자를 떼고 소문자로)
    lecture = path.split('/')[1].rsplit('.',1)[0].lower()

    reader = PdfReader(path)
    text = ''
    for page in reader.pages:
        text += page.extract_text()

    text_spliter = RecursiveCharacterTextSplitter(
        chunk_size=400,
        chunk_overlap=25,
        length_function=len, # 토크나이저 없이 글자 수로 길이를 잰다.
    )
    chunks = text_spliter.split_text(text)

    # id 에 과목명을 붙여야 다른 과목을 넣을 때 덮어쓰지 않는다.
    ids = [f"{lecture}_{i}" for i in range(len(chunks))]
    metas = [{"subject":lecture} for _ in range(len(chunks))] # 청크마다 과목 표시
    coll.upsert(documents=chunks, ids=ids, metadatas=metas)

insert_data('data/pandas.pdf')
insert_data('data/scikit_learn.pdf')
insert_data('data/FASTAPI.pdf')

def search_data(subject:str, query:str) -> None:
    # 해당 과목 안에서만 검색한다.
    results = coll.query(query_texts=[query], n_results=5,
                         where={'subject':{'$eq':subject}})
    context = "\n\n".join(results['documents'][0])
    # 이후 프롬프트 작성, ollama.generate 는 위와 동일

subject = input('물어보고 싶은 과목(fastapi, scikit_learn, pandas)\n')
search_data(subject, input('질문내용\n'))
```
- 과목 필터 없이 검색하면 'fit'이 scikit-learn에도, pandas 설명에도 나와서 엉뚱한 과목 내용이 섞일 수 있다.
- 과목 이름은 파일명에서 만들기 때문에 입력값도 파일명과 똑같이('scikit_learn') 넣어야 검색된다.

----------------------
### LangChain으로 RAG
위에서 직접 했던 '검색 → 프롬프트 → LLM' 과정을 LangChain 체인으로 연결한다.
#### [03_langchain > main.py]
```
import os
import chromadb
from PyPDF2 import PdfReader
from langchain_chroma import Chroma
from langchain_core.documents import Document
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_ollama import OllamaEmbeddings, ChatOllama
from langchain_text_splitters import RecursiveCharacterTextSplitter

# 1. 임베딩 모델 (LangChain 용)
embed = OllamaEmbeddings(base_url="http://localhost:11434", model="nomic-embed-text:latest")

# 2. chromadb 를 LangChain 의 Chroma 로 감싼다.
client = chromadb.PersistentClient(path="./store")
store = Chroma(client=client, collection_name="study", embedding_function=embed)

# 3. 폴더 안의 PDF 를 모두 저장
def add_data(dir:str) -> None:
    for file in os.listdir(dir):
        reader = PdfReader(f'{dir}/{file}')
        text = ''.join(page.extract_text() for page in reader.pages)

        text_spliter = RecursiveCharacterTextSplitter(
            chunk_size=150, chunk_overlap=30, length_function=len)

        # LangChain 은 Document 객체로 저장한다. id 는 안 넣으면 자동 생성
        docs = [Document(page_content=chunk) for chunk in text_spliter.split_text(text)]
        store.add_documents(docs)

# add_data('data')

# 4. LLM + 프롬프트
llm = ChatOllama(model="gemma4:e4b", temperature=0.5)
prompt = ChatPromptTemplate.from_template("""
    [참고문서]의 내용만으로 답변하세요.
    [참고문서]에 없는 내용이라면 "참고문서에 없는 내용이라 답변이 어렵습니다." 라고 대답하세요.
    [참고문서]
    {context}
    [질문내용]
    {question}
""")

# 5. retriever : 질문을 받으면 비슷한 문서 k 개를 찾아주는 검색기
ret = store.as_retriever(search_kwargs={"k":5})

# RunnablePassthrough() : 들어온 질문을 그대로 question 에 넣는다.
# ret : 같은 질문으로 검색한 결과를 context 에 넣는다.
chain = ({'question':RunnablePassthrough(), 'context':ret} | prompt | llm | StrOutputParser())

q = input('pandas, scikit-learn, fast-api 들에 대해서 궁금한 점을 물어 보세요.')
for chunk in chain.stream(q):
    print(chunk, end="", flush=True)
```
```
질문 ──┬─ RunnablePassthrough ──→ question ─┐
       └─ retriever(검색 k=5) ──→ context ──┴→ prompt → llm → StrOutputParser → 답변
```
- "참고문서에 없으면 모른다고 해라"를 넣어야 LLM이 문서에 없는 내용을 지어내는(할루시네이션) 것을 줄일 수 있다.
- retriever는 Document 리스트를 그대로 넘긴다. 깔끔하게 하려면 page_content만 '\n\n'으로 이어 붙이는 함수를 중간에 넣으면 된다.

#### 직접 구현 vs LangChain

| |chromadb + ollama 직접|LangChain|
|---|---|---|
|임베딩|OllamaEmbeddingFunction|OllamaEmbeddings|
|저장|coll.upsert(documents, ids)|store.add_documents(Document)|
|검색|coll.query(n_results=5)|as_retriever(k=5)|
|답변|ollama.generate(prompt)|chain.stream(질문)|
