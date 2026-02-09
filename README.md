# ECI IaaS Cloud QA Project (5인)

## ▪️ 프로젝트 개요
- ECI는 Elice Cloud Infrastructure로 AI 특화 IaaS 클라우드 플랫폼입니다.
- 본 프로젝트는 블랙박스 기법을 이용하여 API 명세를 분석하고 이를 바탕으로 테스트를 수행합니다.
- 144개 테스트 케이스 설계 및 자동화 구축으로 반복 테스트의 효율을 높입니다.
- API 테스트 및 성능 테스트를 통해 상용 서비스 수준의 품질 목표를 검증합니다.
- **QA 프로세스, 자동화 코드, CI 파이프라인, 테스트 리포트**까지 실제 서비스 환경에 맞춰 구성했습니다.

<br>

## ▪️ QA 대상 및 핵심 기능
- **Elice Cloud Infrastructure (ECI)**
 
REST API의 CRUD 중심의 리스크 기반으로 테스트 범위를 정의하였으며 주요 기능은 다음과 같습니다.
<br><br>

| 구분 | 핵심 기능 |
| --- | --- |
| **컴퓨트** | 가상머신, 가상 클러스터 |
| **네트워크** | 네트워크 인터페이스, 서브넷, 가상 네트워크, 공인 IP |
| **블록 스토리지** | 블록 스토리지, 스냅샷, 스냅샷 스케줄러 |
| **오브젝트 스토리지** | 버킷, 사용자 |
| **인프라** | 리전, 영역, 인스턴스 유형, 블록 스토리지 이미지, 공지, 리소스 현황 |
  
<br>

## ▪️테스트 결과 요약

| **항목** | **결과** |
| --- | --- |
| **총 테스트 케이스** | **144개** |
| **자동화 성공 케이스** | **118개** |
| **Jenkins 성공률 평균** | **91.8%** |
<br>

<details>
<summary><strong>📌 Allure 리포트 미리보기</strong></summary>

<img width="1414" height="676" alt="image" src="https://github.com/user-attachments/assets/5903ff61-30cc-4dbd-941c-157a6a715469" />


<br>
<img width="1414" height="676" alt="image" src="https://github.com/user-attachments/assets/e8ccdbce-833f-45fd-a51d-db4db8184278" />

## ▪️ API 분석 및 테스트 케이스 설계

### API 분석 및 명세화

- 명세가 제공되지 않은 환경에서 Postman을 활용해 API 엔드포인트를 식별하고, 요청에 대한 응답을 정리하여 명세서를 작성했습니다.
- 리스크를 고려하여 핵심 기능인 생성, 조회, 수정, 삭제 CRUD를 중심으로 수행했습니다.

<img width="860" height="401" alt="OS-023 PATCH 결함(실제 결과)" src="https://github.com/user-attachments/assets/9dc190da-04bd-4d96-a70d-2f18631b05c6" />

  
<br>

### 테스트 케이스 설계

핵심 API 기능 안정성을 보증하기 위해 다음을 고려해 TC를 설계했습니다.  

* 리스크 기반
* CRUD 중심  
* 예외 처리    
  
<br>

### - 대표 API 명세 및 테스트 케이스 미리보기

<img width="1065" height="347" alt="API 명세서" src="https://github.com/user-attachments/assets/8b208c7c-5cfa-4c1d-bfc5-9059a605fe51" />

<img width="1205" height="192" alt="api tc" src="https://github.com/user-attachments/assets/5eea2a2b-5af0-4c47-9757-100df1af4345" />

<br>
<br>

🔗[전체 API 명세서 보기](https://www.notion.so/ECI-API-2f0e50a9408a80b4a36ce1e2a3c18028?source=copy_link)에서 자세히 확인할 수 있습니다.
🔗[전체 TC 구글 시트 보기](https://docs.google.com/spreadsheets/d/1ukW-_ksjsG7mcopQSL3xjSRuHYVhdtDd-TwmEyRAvTI/edit?gid=1033011905#gid=1033011905)에서 자세히 확인할 수 있습니다.

<br>

## 🛠️ 기술 스택

### Python 버전
- **Python 3.8 이상** (권장: Python 3.10+)

### 브라우저
- **Chrome** (권장 - Selenium 자동화용)
- Chrome WebDriver는 `webdriver-manager`를 통해 자동 설치됩니다

### 주요 라이브러리
- `pytest` - 테스트 프레임워크
- `requests` - API 테스트
- `selenium` - UI 자동화
- `python-dotenv` - 환경 변수 관리
- `allure-pytest` - 테스트 리포팅

## 📦 설치 및 설정

### 1. 저장소 클론
```bash
git clone https://github.com/minojj/Bug-Thresher
cd Bug-Thresher
```

### 2. 가상환경 설정

#### Windows (PowerShell)
```powershell
# 가상환경 생성
python -m venv venv

# 가상환경 활성화
.\venv\Scripts\Activate.ps1

# PowerShell 실행 정책 오류 발생 시
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### macOS / Linux
```bash
# 가상환경 생성
python3 -m venv venv

# 가상환경 활성화
source venv/bin/activate
```

### 3. 의존성 설치
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. 환경 변수 설정 (.env 파일)
프로젝트 루트에 `.env` 파일을 생성하고 다음 내용을 입력합니다:

```dotenv
# 로그인 정보
LOGIN_ID=your_email@example.com
PASSWORD=your_password

# API Base URLs
BASE_URL_INFRA=https://portal.gov.elice.cloud/api/user
BASE_URL_COMPUTE=https://portal.gov.elice.cloud/api/user/resource/compute
BASE_URL_BLOCK_STORAGE=https://portal.gov.elice.cloud/api/user/resource/storage/block_storage
BASE_URL_NETWORK=https://portal.gov.elice.cloud/api/user/resource/network
BASE_URL_OBJECT_STORAGE=https://portal.gov.elice.cloud/api/user/resource/storage/object_storage
```

**⚠️ 주의:** `.env` 파일은 민감한 정보를 포함하므로 Git에 커밋하지 마세요!

## 🧪 테스트 실행

### 전체 테스트 실행
```bash
pytest
```

### 특정 테스트 파일 실행
```bash
# 인프라 테스트
pytest tests/api/test_infra.py

# 컴퓨트 테스트
pytest tests/api/test_compute.py

# 블록 스토리지 테스트
pytest tests/api/test_block_storage.py

# 네트워크 테스트
pytest tests/api/test_network.py

# 오브젝트 스토리지 테스트
pytest tests/api/test_object_storage.py

### 특정 테스트 클래스 실행
```bash
pytest tests/api/test_block_storage.py::TestBlockStorageCRUD
```

### 특정 테스트 케이스 실행
```bash
pytest tests/api/test_block_storage.py::TestBlockStorageCRUD::test_BS003_create_success
```

### 병렬 실행 (속도 향상)
```bash
pytest -n auto
```

### 상세한 출력 보기
```bash
pytest -v
pytest -vv  # 더 상세한 출력
```

## 📊 리포트 생성

### Allure 리포트 생성
```bash
# 테스트 실행 및 결과 저장
pytest --alluredir=reports/allure-results

# 리포트 생성 및 실행 (Allure 설치 필요)
allure serve reports/allure-results
```

### 커버리지 리포트
```bash
pytest --cov=src --cov-report=html
```

리포트는 `reports/` 디렉토리에 저장됩니다.

## 📁 프로젝트 구조

```
Bug-Thresher/
├── .env                          # 환경 변수 (Git 제외)
├── .gitignore                    # Git 제외 파일 목록
├── requirements.txt              # Python 의존성
├── pytest.ini                    # pytest 설정
├── README.md                     # 프로젝트 문서
├── token.txt                     # 토큰 저장 파일
├── Jenkinsfile                   # CI/CD 파이프라인
├── jmeter.log                    # JMeter 로그 파일
│
├── src/                          # 소스 코드
│   ├── config/                   # 설정 파일
│   │   └── config.ini            # 애플리케이션 설정
│   └── utils/                    # 유틸리티
│       ├── __init__.py
│       ├── api_util.py           # API 유틸리티 함수
│       └── allure_helper.py      # Allure 리포트 헬퍼
│
├── tests/                        # 테스트 코드
│   ├── conftest.py               # pytest fixtures (토큰, URL 등)
│   └── api/                      # API 테스트
│       ├── test_block_storage.py # 블록 스토리지 CRUD 테스트
│       ├── test_compute.py       # 컴퓨트 테스트
│       ├── test_infra.py         # 인프라 테스트
│       ├── test_network.py       # 네트워크 테스트
│       └── test_object_storage.py# 오브젝트 스토리지 테스트
│
├── allure-results/               # Allure 테스트 결과 (자동 생성)
│
├── scripts/                      # 유틸리티 스크립트
│   └── get_token.py              # 토큰 발급 스크립트
│
└── reports/                      # 테스트 리포트 (자동 생성)
    ├── logs/                     # 로그 파일
    └── screenshots/              # 스크린샷 (테스트 실패 시)
```

## 🔑 주요 기능

### 1. 자동 토큰 관리
`conftest.py`의 `generate_fresh_token()` 함수가 자동으로 로그인하여 인증 토큰을 생성합니다.

### 2. Fixture 기반 테스트
- `auth_token`: 인증 토큰 자동 생성
- `api_headers`: API 요청 헤더 자동 구성
- `base_url_*`: 환경별 Base URL 관리

### 3. Page Object Model (POM)
UI 테스트는 POM 패턴을 사용하여 유지보수성을 높였습니다.

## 🚀 CI/CD
Jenkins를 통한 자동화된 테스트 실행을 지원합니다.  
자세한 내용은 `Jenkinsfile`을 참조하세요.

## 📝 테스트 작성 가이드

### API 테스트 예시
```python
def test_BS001_list_exists_look_up(self, api_headers, base_url_block_storage):
    """블록 스토리지 목록 조회 테스트"""
    url = f"{base_url_block_storage}?skip=0&count=20"
    response = requests.get(url, headers=api_headers)
    
    assert response.status_code == 200
    assert isinstance(response.json(), list)
```
