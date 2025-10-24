# 🤖 MediaPipe 기초 실습 (공학설계입문)

[cite_start]한경국립대학교 ICT로봇기계공학부 "공학설계입문" 수업 [cite: 1, 2, 6]에서 진행한 MediaPipe 실습 프로젝트입니다.

[cite_start]Google의 MediaPipe 프레임워크 [cite: 100][cite_start]를 사용하여 Python(OpenCV) 환경에서 실시간 손 인식, 얼굴 인식, 이미지 분할(배경 블러) 등 다양한 인공지능 비전 기능을 구현합니다[cite: 12, 13].

## 📌 프로젝트 구성

본 리포지토리에는 다음의 실습 코드 파일이 포함되어 있습니다.

* [cite_start]`hand_detector.py`: MediaPipe의 Hand Detection [cite: 123]을 이용한 손 인식 (키포인트) 실습 코드입니다.
* [cite_start]`face_detector.py`: MediaPipe의 Face Detection [cite: 125]을 이용한 얼굴 인식 (바운딩 박스, 키포인트) 실습 코드입니다.
* [cite_start]`selfie_segmentation.py`: MediaPipe의 Image Segmentation [cite: 121]을 이용한 배경 분리 및 블러 처리 실습 코드입니다.
* [cite_start]`requirements.txt`: 실습에 필요한 Python 패키지 목록입니다[cite: 216].

> [cite_start]**참고:** `.gitignore` 파일이 설정되어 있어 [cite: 260] Python 가상 환경 폴더(`.venv`)와 테스트용 동영상 파일(`.mp4`)은 본 리포지토리에 포함되지 않습니다.

## ⚙️ 실행 환경 설정

[cite_start]본 프로젝트는 **Python 3.9~3.12** 버전에서 테스트되었습니다[cite: 176].


  **Python 가상 환경 생성 (Python 3.12 기준):**
    ```bash
    # (Windows) Python 3.12 버전을 지정하여 .venv 폴더 생성
    py -3.12 -m venv .venv
    ```
.  **가상 환경 활성화:**
    ```bash
    # (Windows PowerShell)
    .\.venv\Scripts\activate
    ```
    * (활성화 시 터미널 앞에 `(.venv)[cite_start]`가 표시됩니다[cite: 211].)

  **필수 패키지 설치:**
    `requirements.txt` 파일을 이용하여 `opencv-python`과 `mediapipe`를 설치합니다[cite: 219].
    ```bash
    # pip 업그레이드
    python.exe -m pip install --upgrade pip
    
    # 패키지 설치
    pip install -r requirements.txt
    ```

## 🚀 실행 방법

[cite_start]가상 환경이 활성화된 터미널에서 원하는 Python 스크립트를 실행합니다[cite: 234].

**1. 손 인식 (Hand Detection)**
```bash
python hand_detector.py
```

**2. 얼굴 인식 (Face Detection)**
```bash
python face_detector.py
```

**3. 셀피 분할 (Selfie Segmentation)**
```bash
python selfie_segmentation.py
```

