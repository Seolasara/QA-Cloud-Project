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
</details>
<br>

## ▪️ API 분석 및 테스트 케이스 설계

### API 분석 및 명세화

- 명세가 제공되지 않은 환경에서 Postman을 활용해 API 엔드포인트를 식별하고, 요청에 대한 응답을 정리하여 명세서를 작성했습니다.
- 리스크를 고려하여 핵심 기능인 생성, 조회, 수정, 삭제 CRUD를 중심으로 수행했습니다.
  
<details>
<summary><strong>📌 Postman을 활용한 API 분석</strong></summary>
<img width="860" height="401" alt="OS-023 PATCH 결함(실제 결과)" src="https://github.com/user-attachments/assets/9dc190da-04bd-4d96-a70d-2f18631b05c6" />
</details>
  
<br>

### 테스트 케이스 설계

핵심 API 기능 안정성을 보증하기 위해 다음을 고려해 TC를 설계했습니다.  

* 리스크 기반
* CRUD 중심  
* 예외 처리    
  
<br>

### - 대표 API 명세 및 테스트 케이스 미리보기

<br>

**[API명세서]**
<img width="1065" height="347" alt="API 명세서" src="https://github.com/user-attachments/assets/8b208c7c-5cfa-4c1d-bfc5-9059a605fe51" />

<br>

🔗[전체 API 명세서 보기](https://www.notion.so/ECI-API-2f0e50a9408a80b4a36ce1e2a3c18028?source=copy_link)에서 자세히 확인할 수 있습니다.

<br>
<br>

**[API 테스트 케이스]**
<img width="1205" height="192" alt="api tc" src="https://github.com/user-attachments/assets/5eea2a2b-5af0-4c47-9757-100df1af4345" />

<br>


<br>

🔗[전체 TC 구글 시트 보기](https://docs.google.com/spreadsheets/d/1ukW-_ksjsG7mcopQSL3xjSRuHYVhdtDd-TwmEyRAvTI/edit?gid=1033011905#gid=1033011905)에서 자세히 확인할 수 있습니다.

<br>

## ▪️ 테스 환경 및 필요 툴

- **Python 3.8 이상**
- **Chrome**
- Chrome WebDriver는 `webdriver-manager`를 통해 자동 설치됩니다

### 주요 라이브러리
- `pytest` - 테스트 프레임워크
- `requests` - API 테스트
- `selenium` - UI 자동화
- `python-dotenv` - 환경 변수 관리
- `allure-pytest` - 테스트 리포팅

<br>

## ▪️ 테스트 실행 방법
<details>
<summary><strong>📌 자세한 테스트 실행법 </strong></summary>

<br>

### 1. 가상환경 설정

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

### 2. 의존성 설치
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 3. 환경 변수 설정 (.env 파일)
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

### 4-1. 전체 테스트 실행
```bash
pytest
```

### 4-2. 특정 테스트 파일 실행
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

### 상세한 출력 보기
```bash
pytest -v
pytest -vv  # 더 상세한 출력
```
</details>

<br>
<br>

## ▪️ 리포트 생성

### Allure 리포트 생성
```bash
# 테스트 실행 및 결과 저장
pytest --alluredir=reports/allure-results

# 리포트 생성 및 실행 (Allure 설치 필요)
allure serve reports/allure-results
```
리포트는 `reports/` 디렉토리에 저장됩니다.

<br>

## ▪️ 주요 기능

### 1. 자동 토큰 관리
`conftest.py`의 `generate_fresh_token()` 함수가 자동으로 로그인하여 인증 토큰을 생성합니다.

### 2. Fixture 기반 테스트
- `auth_token`: 인증 토큰 자동 생성
- `api_headers`: API 요청 헤더 자동 구성
- `base_url_*`: 환경별 Base URL 관리
- `resouce_factory`: 테스트 전후처리 데이터 관리

<br>

## ▪️ CI/CD
Jenkins를 통한 자동화된 테스트 실행을 지원합니다.  
<br>

<img width="307" height="300" alt="Jenkins CI pipeline" src="https://github.com/user-attachments/assets/9cb74630-095e-4a76-a20d-5d5fccbeb7f2" />

<br>

## ▪️ 프로젝트 핵심 성과

### 주요 성과
- **핵심 CRUD기능 상용 서비스 수준 품질 확보**
- **토큰 추출/헤더 자동 구성/리소스 팩토리 픽스처** 로 테스트 안정성 및 독립성 유지
- **Allure 데코레이션 활용한 예외 케이스 시각화**로 보고 체계 개선
- **Jenkins CI**로 자동 테스트 파이프라인 구축
- IaaS 클라우드 서비스 **누락 결함** 5개 발견

