# 🤳 IIEII 사물 인식 프로젝트 #
## 📔 **프로젝트 개요**
- [실전 머신러닝]을 실습 하며 배운 머신러닝 기반으로 사물 분류 웹서비스 개발
- [프로젝트 소개 상세 노션 페이지](https://onyx-linen-fe0.notion.site/IIEII-84598579ff8e447ba3c44949792673d6)


## :computer: 결과물
[서비스 시연 영상](https://youtu.be/MCFPAsU_WGo)


## :dart: 목표
- Django와 머신러닝을 활용하여 기한 내에 프로젝트 완성을 목표
- CNN/YOLO를 이용하여 이미지 탐색(detection)하는 과정 이해


## ⏲️ 개발기간
2022년 10월 17일 ~ 2022년 10월 20일


## 🧙 멤버구성
팀장 [김병문](https://github.com/kbm1933)
팀원 [김동익](https://github.com/DongIkkk), [오형석](https://github.com/auberr), [이혜원](https://github.com/wonprogrammer), [최정윤](https://github.com/uniqquej)


## 주요 구현 기능
- 핵심 기능
    - 머신러닝
        - [사물 인식] 업로드 된 사진이 과일인지 아닌지 분류
        - 과일로 분류된 사진은 어떤 과일인지 분류
    - 장고
        - 사진 파일 업로드 기능 구현
        - 업로드된 사진 클릭하면 페이지 이동, 해당 이미지 카테고리 출력


## 주요 구현 방법
- 머신러닝
   - 사용한 데이터셋
        [Fruit 360 | Kaggle | Dataset](https://www.kaggle.com/datasets/moltean/fruits)

  - 사용한 라벨링 툴
        [Label Studio](https://github.com/heartexlabs/labelImg)

   - 사용한 머신러닝(딥러닝) 모델
        [YOLOv5](https://github.com/ultralytics/yolov5)

   - 라벨링한 데이터를 학습한 컴퓨터
        [Colab notebooks](https://colab.research.google.com/)

- 장고
  - django 


##  __Wireframe__ 
[상세보기](https://www.figma.com/file/9Xu1UFFRoiBmwK55T0xZOc/3_team_project?node-id=0%3A1)

<img src="https://user-images.githubusercontent.com/6766202/196686022-c94fbd47-9ff4-4fd5-82e2-13d4d9cf3dc5.png">


##  __ERD__ 
[상세보기](https://www.notion.so/IIEII-84598579ff8e447ba3c44949792673d6#4cced25164be4a53a0b0d61844214a0e)

<img src="https://user-images.githubusercontent.com/6766202/197086232-85dbae6d-7201-4c02-861e-20918574b791.png">


##  __API doc__ 
[상세보기](https://www.notion.so/IIEII-84598579ff8e447ba3c44949792673d6#431e9dacc4a8427aabbf752b7a0664bf)

<img src="https://user-images.githubusercontent.com/6766202/197086709-40bed50e-f157-40df-b8f4-0ccbddd5d3c2.png">
<img src="https://user-images.githubusercontent.com/6766202/197086744-1d420f32-162b-4d51-96a3-ff07717ee31a.png">
