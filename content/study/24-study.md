---
title: "24. YOLO"
date: 2026-10-13
draft: false
tags: ["yolo", "opencv", "object detection"]
categories: ["STUDY"]
summary: "이어드림2026 서비스 개발 수업 정리"
weight: 24
---
### YOLO란?
YOLO(You Only Look Once)는 사진 속에서 '무엇이 어디에 있는지' 찾아내는 객체 탐지(Object Detection) 모델이다.

이미지를 여러 번 나눠 보지 않고 **한 번만 보고(one-shot)** 위치(박스)와 종류(클래스)를 동시에 예측하기 때문에 빨라서 영상, 카메라 같은 실시간 처리에 많이 쓴다.
```
[이미지] → YOLO (한 번에 처리) → 박스 좌표 + 클래스 + 정확도
                                  (x1,y1,x2,y2)  person   0.91
```

|작업|모델 파일|결과|
|---|---|---|
|탐지 (Detect)|yolo26n.pt|박스 + 클래스|
|분류 (Classify)|yolo26n-cls.pt|이미지 전체의 클래스 하나|

- 'n'은 nano(가장 작은 크기)를 뜻한다. 작을수록 빠르고, 클수록 정확하다.
- 'ultralytics' 라이브러리로 모델 불러오기, 예측, 학습을 모두 할 수 있다.

#### [basic > requirements.txt]
```
# GTX1660 기준 (GPU 의 CUDA 버전에 맞는 torch 를 받는다)
--extra-index-url https://download.pytorch.org/whl/cu130/
torch==2.11.0+cu130
torchvision==0.26.0+cu130
ultralytics
# 이미지 보여주기
matplotlib
# 그리기, 영상 처리
opencv-python
```

----------------------
### 첫 예측
#### [basic > 01_start.py]
```
from pathlib import Path

import torch
import torchvision
from ultralytics import YOLO

# GPU 를 쓸 수 있는지 확인
print(f'pytorch 버전 : {torch.__version__}')
print(f'GPU 사용 가능 여부 : {torch.cuda.is_available()}')
if torch.cuda.is_available():
    print(f'사용중인 GPU 장치 이름 : {torch.cuda.get_device_name(0)}')

curr_dir = Path(__file__).resolve().parent
run_dir = f"{curr_dir}/runs/MyProject"

model = YOLO('yolo26n.pt') # 파일이 없으면 자동으로 다운로드 받는다.
model.predict(source="https://ultralytics.com/images/bus.jpg", # 대상 파일 (URL 도 가능)
              save=True,        # 결과 이미지 저장 여부
              conf=0.5,         # 정확도 0.5 이상만 표시
              project=run_dir,  # runs/MyProject/result 폴더 안에 저장
              name="result",
              exist_ok=True)    # 덮어쓰기 여부
print("예측 완료 runs/MyProject/result/ 안에 결과가 저장 되었어요.")
```

----------------------
### 결과 직접 그리기
predict() 결과에서 박스 정보를 꺼내 matplotlib 으로 직접 그린다.
#### [basic > 02_draw.py]
```
import matplotlib.pylab as plt
import matplotlib.patches as patch

results = model.predict(source="bus.jpg", conf=0.5, project=run_dir, name="result", exist_ok=True)
print(f'걸린시간 : {results[0].speed}')
print(f'이미지 크기 : {results[0].orig_img.shape}') # orig_img : 원본 이미지 배열

fig,ax = plt.subplots(figsize=(10,8))
# YOLO(OpenCV) 는 이미지를 RGB 가 아닌 BGR 순서로 가지고 있다.
# [..., ::-1] 로 채널 순서를 뒤집어야 색이 제대로 나온다.
ax.imshow(results[0].orig_img[..., ::-1])

colors = {0:'purple',5:'green'} # 분류에 따른 색상 (0:사람, 5:버스)
for box in results[0].boxes:
    # data : 꼭지점 좌표(x1,y1,x2,y2), 정확도, 분류아이디
    # xywh : 중심점 좌표(x,y), 가로, 세로 크기
    x1,y1,x2,y2,conf,cls_id = box.data.tolist()[0]
    x,y,w,h = box.xywh.tolist()[0]
    cls_id = int(cls_id) # 실수(0.0)로 나오기 때문에 정수로 변환
    color = colors.get(cls_id,'red') # 없는 클래스는 빨간색

    rect = patch.Rectangle(
        (x1,y1),w,h,        # (좌상단 꼭지점),넓이,높이
        linewidth=3,
        edgecolor=color,    # 라인 색상
        facecolor='none'    # 채우기 없음
    )
    ax.add_patch(rect)

    # 클래스 이름과 정확도 넣기
    label_text = f"{results[0].names[cls_id]}({conf:.2f})"
    ax.text(x1,y1-10,label_text,color='white',fontsize=12,weight='bold',backgroundcolor=color)

plt.axis('off') # 눈금자 숨기기
plt.show()
```

|속성|내용|
|---|---|
|box.xyxy|좌상단(x1,y1), 우하단(x2,y2)|
|box.xywh|중심점(x,y), 가로, 세로|
|box.conf|정확도|
|box.cls|클래스 번호|
|box.data|xyxy + conf + cls 를 한 번에|

```
(x1,y1)──────────┐
   │      w       │
   │   (x,y)● h   │
   │              │
   └──────────(x2,y2)
```

----------------------
### 분류 모델 학습 (Fashion-MNIST)
옷 이미지 10종류를 분류하는 모델을 학습시킨다.
#### [basic > 03_train.py]
```
import os
from torchvision import datasets
from ultralytics import YOLO

class_names = ["T-shirt", "Trouser", "Pullover", "Dress", "Coat",
               "Sandal", "Shirt", "Sneaker", "Bag", "Ankle-boot"]

# 1. fashion-mnist 를 받아서 폴더 구조로 저장
def download_image(split='train'):
    is_train = True if split == 'train' else False # 학습용, 시험용 여부
    dataset = datasets.FashionMNIST(root="./data",train=is_train, download=True)

    for idx in range(len(dataset)):
        img,label = dataset[idx]        # 이미지 객체, 정답 라벨(숫자)
        label_name = class_names[label] # 번호 -> 분류 이름
        # 분류모델 학습시 폴더 이름이 반드시 [라벨이름] 이 되어야 한다.
        save_dir = f'fashion_mnist/{split}/{label_name}'
        os.makedirs(save_dir,exist_ok=True)
        img.save(f'{save_dir}/{idx}.jpg')
    print(f'{split} 이미지 저장')

# download_image('train')
# download_image('test')

# 2. 학습 (윈도우에서는 workers 사용시 __main__ 안에서 실행해야 한다.)
if __name__ == '__main__':
    model = YOLO('yolo26n-cls.pt') # 분류용 모델
    model.train(
        data = 'fashion_mnist', # 학습데이터 폴더 경로
        exist_ok=True,
        epochs=5,   # 전체 데이터 학습 횟수
        imgsz=28,   # 이미지 크기 (28*28)
        batch=64,   # 한번에 처리할 수
        workers=1,  # 데이터 로딩에 사용할 스레드 수
    )
```
```
fashion_mnist/
 ├─ train/
 │   ├─ T-shirt/ 0.jpg, 1.jpg ...
 │   └─ Shirt/ ...
 └─ test/
     └─ ...
```
- 학습이 끝나면 runs/classify/train/weights/best.pt 에 가장 좋은 모델이 저장된다.

#### [basic > 04_test.py]
```
model = YOLO('data/best.pt') # 학습한 모델 불러오기
results = model.predict(source='fashion_mnist/test/Shirt/4.jpg', save=True,
                        project=f'{curr_dir}/runs/predict', name="test_result", exist_ok=True)
result = results[0]
# 분류 모델은 boxes 대신 probs 에 결과가 들어있다.
print(f'1등 class idx : {result.probs.top1}')
print(f'1등 확률 : {result.probs.top1conf}')
print(f'1~5위 class idx : {result.probs.top5}')
print(f'1~5위 확률 : {result.probs.top5conf.tolist()}')

import matplotlib.pyplot as plt
plt.title(result.names[result.probs.top1]) # 1등 클래스 이름을 제목으로
plt.imshow(result.orig_img)
plt.axis('off')
plt.show()
```

| |탐지 (Detect)|분류 (Classify)|
|---|---|---|
|결과|result.boxes|result.probs|
|데이터 준비|이미지 + 라벨(좌표) 파일|클래스 이름 폴더에 이미지|

----------------------
### 영상 예측
source 에 영상 파일을 넣으면 프레임마다 탐지한다.
#### [basic > 05_video_predict.py / 06_video_predict.py]
```
model = YOLO('yolo26n.pt')
results = model.predict(
    source="data/sample.mp4", # 0 또는 1 로 바꾸면 카메라 내용을 받아온다.
    conf=0.5,
    show=True,          # 별도의 창으로 화면 보여주기
    save=False,         # 탐지 결과 저장 여부
    imgsz=[480,640],    # 사이즈 조정
    verbose=False,      # 프레임 관련 로그 출력 여부
    stream=True,        # (06) 결과를 한 번에 모으지 않고 프레임마다 하나씩 준다.
    classes=[0]         # (06) 인식할 클래스 지정 (사람 : 0)
)

for r in results: # stream=True 일 때는 반복문을 돌려야 실행된다.
    print(f'탐지정보 : {r.boxes}')
```
- stream=False 면 모든 프레임 결과를 리스트에 쌓아서 긴 영상은 메모리가 부족해진다.

----------------------
### OpenCV 로 실시간 추적
show=True 대신 OpenCV 창에 직접 띄우면 화면을 원하는 대로 다룰 수 있다.
#### [basic > 07_open_cv.py]
```
import cv2
from ultralytics import YOLO

model = YOLO('yolo26n.pt')
cap = cv2.VideoCapture('data/sample.mp4') # 0 이면 카메라

if not cap.isOpened():
    print('비디오에 이상이 있습니다.')
    exit()

while True:
    success,frame = cap.read() # (성공여부, 이미지 프레임)
    if not success:
        break

    results = model.track(  # track : 이전 프레임을 기억해서 같은 객체에 같은 id 부여
        source=frame,
        persist=True,       # 이전 프레임 기억
        conf=0.5,
        imgsz=[480,640],    # 해상도 조정 (속도 향상)
        classes=[0,2],      # 0번:사람, 2번:자동차만
        verbose=False
    )

    yolo_frame = results[0].plot() # 탐지 결과(박스, 라벨)가 그려진 이미지
    resize_frame = cv2.resize(yolo_frame,(480,640)) # (가로, 세로)
    cv2.imshow("YOLO 실시간 추적",resize_frame)

    # 1/1000초 마다 q 가 눌렸는지 확인
    if cv2.waitKey(1) & 0xFF == ord("q"):
        break

cap.release()
cv2.destroyAllWindows()
```

| |predict|track|
|---|---|---|
|프레임 관계|매 프레임 따로|이전 프레임 기억|
|결과|박스, 클래스|박스, 클래스 + 추적 id|

----------------------
### 사람 탐지시 캡쳐
07 과 같은 반복문에서 사람이 탐지되면 일정 간격으로 사진을 저장한다.
#### [basic > 08_monitor.py] (07 과 다른 부분)
```
import datetime

dir = "C:/capture"
os.makedirs(dir,exist_ok=True)
i = 0
while True:
    i += 1
    success,frame = cap.read()
    if not success:
        break

    results = model.predict(frame, conf=0.5, show=False, verbose=False, classes=[0])

    if len(results[0].boxes.xyxy.tolist()) > 0: # 박스가 하나라도 있으면 탐지
        print('사람 탐지')
        if i%60 == 0: # 매 프레임 저장하면 너무 많아서 60 프레임마다 저장
            ftime = datetime.datetime.now().strftime("%Y_%m_%d_%H%M%S")
            cv2.imwrite(f"{dir}/{ftime}.jpg",frame) # 원본 프레임 저장
            print(f"{ftime}.jpg 가 저장됨")
    ...
```

----------------------
### 나만의 데이터로 탐지 모델 만들기
마우스를 탐지하는 모델을 만든다.
```
[09] 영상 → 이미지 캡쳐 → 라벨링(박스 그리기) → data.yaml → [10] 학습 → [11] 카메라 테스트
```
#### [basic > 09_capture.py]
```
cap = cv2.VideoCapture("data/mouse.mp4")
save_dir = "dataset/source"
os.makedirs(save_dir,exist_ok=True)

f_cnt = 0 # 프레임 수
c_cnt = 0 # 캡쳐 수
while True:
    success,frame = cap.read()
    if not success:
        break

    resize_frame = cv2.resize(frame,(480,640))
    cv2.imshow('mouse',resize_frame)

    if f_cnt%30 == 0: # 30 프레임마다 한 장씩 저장 (비슷한 사진이 너무 많아지지 않게)
        cv2.imwrite(f"{save_dir}/{c_cnt}.jpg",resize_frame)
        c_cnt += 1
    f_cnt += 1

    if cv2.waitKey(1) & 0xFF == ord("q"):
        break
```
- 저장된 이미지에 라벨링 도구로 박스를 그리고 YOLO 형식(images / labels + data.yaml)으로 내보낸다.

#### [basic > 10_train.py / 11_test.py] (03, 04 와 다른 부분)
```
# 10 : 탐지 모델 학습 - data 에 폴더 대신 data.yaml 을 준다.
model = YOLO('yolo26n.pt')
results = model.train(data='dataset/dataset2/data.yaml', epochs=10,
                      imgsz=[480,640], batch=16, workers=2, exist_ok=True)
print(results.results_dict) # 종합 점수 (precision, recall, mAP 등)

# 11 : 학습한 모델로 카메라 실시간 탐지 (07 의 반복문과 같다)
model = YOLO('best.pt')
cap = cv2.VideoCapture(0) # 0 : 기본 카메라
...
    results = model.predict(frame, conf=0.5, imgsz=[480,640], verbose=False, classes=[0,1])
```
- classes 번호는 data.yaml 의 names 순서를 따른다.
