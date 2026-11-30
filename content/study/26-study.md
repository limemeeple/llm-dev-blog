---
title: "26. Docker"
date: 2026-10-19
draft: false
tags: ["docker", "container", "dockerfile"]
categories: ["STUDY"]
summary: "이어드림2026 서비스 개발 수업 정리"
weight: 26
---
### Docker란?
프로그램을 **컨테이너**라는 독립된 공간에 설치해서 실행하는 도구이다.

내 PC에 직접 설치하면 버전 충돌이나 삭제 후 찌꺼기 같은 문제가 생기는데, 컨테이너는 지우면 깔끔하게 사라지고 어디서든 같은 환경으로 다시 만들 수 있다.
|용어|비유|의미|
|---|---|---|
|이미지(Image)|설치파일 (mariadb.exe)|프로그램 원본|
|컨테이너(Container)|설치된 프로그램|이미지를 실행한 독립된 공간|
|볼륨(Volume)|공용 폴더|로컬과 컨테이너 사이를 잇는 폴더|
|Dockerfile|설치 설명서|이미지에서 실행할 내용을 미리 정의|

```
[이미지] ── docker run ──→ [컨테이너1]
         └─ docker run ──→ [컨테이너2]   ← 이미지 하나로 컨테이너 여러 개 가능
```

----------------------
### 이미지
#### [01_image.sh]
```
# 이미지 검색
docker search mariadb

# 이미지 다운로드
# docker pull [이미지명]:[버전]  (버전 생략 시 latest)
docker pull mariadb:11.8.3

# 이미지 리스트
docker images

# 이미지 삭제
docker rmi mariadb
```

----------------------
### 컨테이너
#### [02_container.sh]
```
# docker run [옵션들] [사용이미지]
# --name : 컨테이너이름(지정하지 않으면 임의의 이름으로 만든다.)
# -d : background 로 실행 하라
# -p [부르는포트]:[컨테이너 안의 포트]
# --restart=always : 도커가 켜지면 항상 재실행(선택)
# -e : 환경변수(설치 전에 정해야 하는 것들)
docker run --name mariadb -d -p 3306:3306 --restart=always -e MYSQL_ROOT_PASSWORD=비밀번호 mariadb:11.8.3

# 컨테이너 목록
# -a : 꺼진 것까지 모두 보여줌(이 옵션이 없으면 실행 중인 것만)
docker ps -a

# 정지 / 시작 / 재시작
docker stop mariadb
docker start mariadb
docker restart mariadb

# 컨테이너 삭제 - 이때 컨테이너 내의 모든 데이터가 사라진다.
# -f : 실행 중이어도 강제로 지운다.
docker container rm -f mariadb
```
#### 자주 쓰는 run 옵션
|옵션|의미|예시|
|---|---|---|
|--name|컨테이너 이름|--name mariadb|
|-d|백그라운드 실행|-d|
|-p|포트 연결 (로컬:컨테이너)|-p 80:8000|
|-e|환경변수|-e MYSQL_ROOT_PASSWORD=...|
|-v|볼륨 연결 (로컬:컨테이너)|-v C:\db:/var/lib/mysql|
|-w|작업 디렉토리|-w /app|
|-it|터미널 연결|-it|
|--gpus=all|GPU 사용|--gpus=all|

----------------------
### 볼륨
컨테이너를 지우면 안의 데이터도 같이 사라진다. 볼륨으로 로컬 폴더와 연결해두면 데이터가 로컬에 남는다.
#### [03_volume.sh]
```
# -v [로컬경로]:[컨테이너 내 경로]
# MariaDB 는 /var/lib/mysql 에 데이터를 저장하므로 그 경로를 C:\db 와 연결
docker run -d --name mariadb -p 3306:3306 -e MYSQL_ROOT_PASSWORD=비밀번호 -v C:\db:/var/lib/mysql mariadb:11.8.3
```
```
-- DB 접속 후 할 일
SHOW VARIABLES LIKE 'character_set%';   -- 캐릭터셋 확인

CREATE USER 'web_user'@'%' IDENTIFIED BY '비밀번호';
GRANT ALL PRIVILEGES ON *.* TO 'web_user'@'%';

CREATE DATABASE mydb;
USE mydb;
CREATE TABLE member(
    id VARCHAR(50) PRIMARY KEY,
    pw VARCHAR(100),
    name VARCHAR(50),
    gender VARCHAR(4),
    age INT(3),
    email VARCHAR(50)
);
```
```
# 컨테이너를 지우고
docker container rm -f mariadb
# 같은 -v 옵션으로 다시 만들면 member 테이블과 데이터가 그대로 남아 있다.
```
- 장점 1. 컨테이너가 지워져도 로컬에 데이터가 남는다.
- 장점 2. 로컬과 컨테이너 사이에 파일 교환이 쉽다.

----------------------
### Ollama + FastAPI 컨테이너
#### [04_ollama.sh]
```
# 1. Ollama 컨테이너 (설치와 삭제가 쉬워서 도커로 올린다)
docker pull ollama/ollama
nvidia-smi   # GPU 사용 가능 여부 확인

# --gpus=all : 가용되는 GPU 모두 사용(GPU 사용 가능 환경에서만)
# 모델 파일은 C:\ollama 에 저장되도록 볼륨 연결
docker run -d --gpus=all -v C:\ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama

# 컨테이너 내부 터미널로 들어가기
# docker exec -it [컨테이너] /bin/bash
docker exec -it ollama /bin/bash
ollama run gemma4:e4b
```
```
# 2. FastAPI 컨테이너
# 18번(LangChain 1)에서 만든 소스를 C:\fastapi\app 에 복사 (.env, .idea, __pycache__ 제외)
# 받은 적 없는 이미지(python:3.14-slim)는 run 할 때 자동으로 다운로드 된다.
# -it 를 주면 터미널 연결을 기다리며 꺼지지 않고 대기한다.
docker run -d -it --name fastapi -p 80:8000 -v C:\fastapi\app:/app python:3.14-slim

docker exec -it fastapi /bin/bash
cd /app
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --workers 1
```
#### 컨테이너끼리 통신하기
- FastAPI 컨테이너 안에서 'localhost'는 FastAPI 컨테이너 자기 자신이다. 그래서 'localhost:11434'로는 Ollama를 찾을 수 없다.
- 도커 내부 네트워크의 주소(기본 게이트웨이 172.17.0.1)를 통해 호출해야 한다.
```
# llm 을 부르는 부분에 base_url 추가
model = ChatOllama(base_url="http://172.17.0.1:11434", model="gemma4:e4b")
```
```
[브라우저] ─ :80 ─→ [fastapi 컨테이너 :8000] ─ 172.17.0.1:11434 ─→ [ollama 컨테이너]
```

----------------------
### 실행 명령까지 한 번에
매번 'exec'로 들어가서 설치하고 실행하는 대신, 컨테이너를 만들 때 명령어를 같이 준다.
#### [05_command.sh]
```
# 22번(RAG 2) 웹 서비스를 C:\fastapi\app 으로 복사 후 base_url 수정
# llm_service.py
model = ChatOllama(base_url='http://172.17.0.1:11434',model="gemma4:e4b", temperature=0.2)
# rag_service.py
embed_fn = OllamaEmbeddings(base_url="http://172.17.0.1:11434",model="bge-m3:latest")
```
```
# -w : /app 에서 작업
# sh -c "명령1 && 명령2" : 컨테이너가 시작되면 명령을 순서대로 실행
docker run -d --name fastapi -p 80:8000 -v C:\fastapi\app:/app -w /app python:3.14-slim sh -c "pip install -r requirements.txt && uvicorn main:app --host 0.0.0.0"
```

----------------------
### Dockerfile
긴 run 명령을 파일로 정리해서 나만의 이미지를 만든다.
#### [fastapi.Dockerfile]
```
# Dockerfile 의 주석은 줄 맨 앞에만 쓸 수 있다.
# 기반 이미지
FROM python:3.14-slim

# -w /app 과 같다
WORKDIR /app

# 컨테이너가 시작될 때 실행할 명령 (sh -c "..." 와 같다)
CMD ["sh", "-c", "pip install -r requirements.txt && uvicorn main:app --workers 4 --host 0.0.0.0"]
```
```
# build - Dockerfile 로 이미지 생성
# docker build -t [이미지 이름] -f [Dockerfile] [빌드위치]
docker build -t fastapi-app -f fastapi.Dockerfile .

# run - 만든 이미지로 컨테이너 생성 (명령이 짧아진다)
docker run -d --name fastapi -p 80:8000 -v C:\fastapi\app:/app fastapi-app
```
|Dockerfile|run 옵션|
|---|---|
|FROM python:3.14-slim|사용 이미지|
|WORKDIR /app|-w /app|
|CMD [...]|sh -c "..."|
