# 텍스트 파일 키워드 검색기

## 1\. Python 버전 및 외부 패키지 안내

* **Python 버전:** Python 3.10 이상
* **외부 패키지:** 웹 실행(`search\_web.py`)에 `gradio`를 사용합니다. `csv`, `datetime`, `pathlib`, `typing`은 Python 표준 라이브러리이므로 별도 설치가 필요하지 않습니다.
* **설치 명령:**

```bash
  pip install -r requirements.txt
  ```

## 2\. 파일 및 폴더 구성

ZIP을 푼 프로젝트 루트 폴더에 아래 파일과 예시 폴더가 함께 위치해야 합니다.

* `search\_before.py`: 개선 전 기본 프로그램 (`run\_search`)
* `search\_after.py`: 구조 개선판 — 기능 추가 없이 역할 분리 및 Strategy 패턴 적용 (`sort\_by\_filename`, `find\_matching\_files`, `apply\_sort\_strategy`, `append\_history`, `main`)
* `search\_final.py`: 터미널 최종판 — 공백 검증(`validate\_keyword`), 파일명순(`sort\_by\_filename`) 및 일치도순(`sort\_by\_relevance`) 전략, 검색(`search\_files`), CSV 저장(`append\_search\_history`), 실행(`main`)
* `search\_web.py`: Gradio 웹 인터페이스 실행본 (`run\_web\_search`, `ensure\_sample\_files`)
* `run\_tests.py`: 정상·경계·오류 입력 및 CSV 헤더·행 값·예외 처리를 검증하는 독립 검사 스크립트 (`run\_all\_tests`)
* `requirements.txt`: 외부 패키지 의존성 목록 (`gradio`)
* `예시텍스트폴더/`: 샘플 텍스트 파일(`a.txt`, `b.txt`, `c.txt`) 보관 폴더

## 3\. 실행 방법

압축을 푼 프로젝트 폴더로 이동한 뒤 아래 명령으로 실행합니다.

```bash
python search\_before.py
python search\_after.py
python search\_final.py
python search\_web.py
```

## 4\. 검사 방법

독립 검사 스크립트를 실행해 검색 결과, 정렬 순서, 예외 처리, CSV 헤더 및 행 추가 여부를 확인합니다.

```bash
python run\_tests.py
```


