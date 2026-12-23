# Lee Gi Jun
**Backend Developer | LLM / RAG**

AI 기능(LLM, RAG)을 실제 서비스로 설계하고 배포하는 백엔드 개발자를 목표로 하고 있습니다.
텍스트 분류, 검색 증강 생성(RAG) 등 다양한 방식으로 AI 모델을 서비스에 연동하는 경험을 쌓고 있습니다.

<hr>

📋 Languages<br /><br />
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
<br /><br />

🤖 AI / Machine Learning<br /><br />
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge&logoColor=white)
<br /><br />

⚙️ Backend<br /><br />
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
<br /><br />

🎨 Frontend<br /><br />
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
<br /><br />

☁️ Cloud & Infra (팀 프로젝트에서 CI/CD 구성, 입문 수준)<br /><br />
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=github&logoColor=white)
<br /><br />

🛠️ Tools<br /><br />
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
<br /><br />

📜 Certifications<br /><br />
![정보처리기사](https://img.shields.io/badge/정보처리기사-blue?style=for-the-badge)
![SQLD](https://img.shields.io/badge/SQLD-blue?style=for-the-badge)
<br /><br />

🏆 Awards<br /><br />
> IBM x RedHat AI Transformation - AX Academy 최종 프로젝트 최우수상
>
> IBM x RedHat AI Transformation - AX Academy 우수훈련생 개인상

📬 Contact<br />
> Tistory : [개발자 이기준 블로그](https://myblog73329.tistory.com/)
>
> Email : <dlrlwms11@gmail.com>


<hr>

🚀 Featured Projects<br /><br />

### HANDOVER — 인수인계 업무보조 챗봇 + 신입 적응도 리포트

**팀 프로젝트(3인, 팀장) | 인수인계서와 협업 자료를 근거로 답하는 RAG 챗봇으로 신입의 반복 질문을 줄이고, 체크리스트 완료를 질문 기록과 교차 검증해 사수에게 적응도 리포트를 제공하는 서비스입니다.**

**담당 역할 (팀장)**
- 데이터 모델·API 명세를 먼저 확정해 병렬 개발 충돌 최소화
- 챗봇 RAG, 체크리스트 초안 생성, 적응도 리포트 등 AI 파이프라인 설계·구현, 테스트 코드 담당

**핵심 구현**
- LangGraph 기반 RAG 챗봇: 배정 범위 검색 → LLM 재정렬 → 답변 가능 여부 판단·생성 → 빠진 것이 있으면 단어 검색(BM25)으로 다시 찾기 → 근거 인용. 자료에 없으면 지어내지 않고 거절. 자료가 작으면(1만 자 이하) 전부 읽어 응답 시간을 줄임
- "답이 있는가"는 거리 임계값 대신 LLM이 읽고 판단 (답이 있는 질문 140개 중 22개가, 문서 밖 질문 중 가장 가까운 것보다 거리가 멀었음)
- 적응도 리포트: 4개 신호를 **서버가 계산**하고 LLM은 사수용 요약만 작성
- 보안: 다른 사수가 남의 신입 리포트·챗로그를 조회할 수 있는 결함을 재현해 수정하고 통합 테스트로 고정

**팀 프로젝트 이후 개인 확장: 협업 자료까지 근거로 답하기**
- PR·토론·문서·회의록 공개 자료 20,491건으로 평가 체계를 만들고, 지표와 통과 기준을 측정 전에 고정 (연습/시험 분리)
- 개선할 때 보지 않은 시험에서 통과한 뒤 서비스에 적용: 근거 F1 1차 57.7% → 76.8%, 새 문제로 본 2차는 1차 구성 대비 68.4% → 74.7%
- 재검색이 효과 없던 원인(벡터 검색이 번호·이름을 못 찾음)을 분석해, 단어 검색을 더해 개선
- 응답이 8초대로 느려진 원인을 단계별로 재고, 작은 자료는 전부 읽도록 바꿔 3초대로 단축 (답한 수·출처 일치는 거의 같음)
- 작은 데모 문서에서는 전부 읽기와 답변 모델 교체로, 문서 관련 140개 중 답한 수 116 → 137 (응답 시간 중앙값은 1.9초 → 3.3초)

**GitHub: https://github.com/Leegijun11/Handover_rag** <br>

**Tech**<br>
AI/RAG: <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white"> <img src="https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge&logoColor=white">
<br>
BE: <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<br>
FE: <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black">
<br>
Test: <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white">

<hr>

### 스미싱 문자 판별 및 대처 가이드

**개인 프로젝트 | BERT로 스미싱 문자 유형을 분류하고, RAG로 검색한 유형별 공식 대처방법을 바탕으로 LLM이 위험도와 행동 가이드를 안내하는 서비스입니다. 설계 주장을 평가셋과 지표로 직접 검증하고, 입증되지 않은 주장은 입증되지 않았다고 기록했습니다.**

**핵심 구현**
- BERT(KLUE) 유형 분류 → ChromaDB RAG → LLM 판정(Pydantic 검증 + 형식 오류 시 자동 재시도) 파이프라인 구현. 분류 확신도가 낮으면 후보 유형을 함께 검색해 LLM이 최종 판단하도록 설계
- 평가 체계: 학습과 분리한 평가셋 4종(hold-out test, 어려운 문자, 최종 검증용 고정셋, 인젝션)을 만들고, 사전에 합격 기준을 문서로 고정한 뒤 6개 구성(LLM 단독 / BERT 단독 / BERT+LLM / +RAG 등)을 같은 코드 경로에서 비교. 정확도뿐 아니라 "사기를 안전으로 판정한 건수", 비용, 지연, 재시도율, 가이드 환각을 측정
- 결과: 서비스 구성(BERT+RAG+LLM)에서 사기 96건 중 "안전" 판정 1건 (인젝션 방어를 더한 구성은 0건). 정상 문자 경고는 LLM 단독 8건 → 3건 (표본이 작아 방향만 확인)
- 측정으로 바로잡은 것: 요청당 LLM이 2번 호출되던 결함(재시도율 100%)을 계측으로 발견해 프롬프트를 고침 (최종 측정 8.7%, 합격선 5%에는 미달). "BERT 확신도가 높으면 LLM을 생략해 비용 절감"하려던 설계는 사기 놓침 위험이 확인돼 기본값에서 끔 (비용 절감 주장은 지지되지 않음)
- 프롬프트 인젝션 방어: 문자 속 명령이 방어 없는 구성의 판정을 뒤집는 것을 측정으로 확인(개발용 12건 중 5건). 코드(정규식)·프롬프트 방어를 구현해 비교하고, 서비스 기본은 코드 방어 + 화면 경고. 따로 쓴 새 표현 8건은 정규식이 하나도 탐지하지 못해 한계로 기록
- 데이터 보강 재학습: 평가셋과의 중복(완전·유사)을 자동 차단한 뒤 학습 데이터를 보강하고, 사전 채택 규칙으로 재학습 모델 채택 여부 결정
- 남은 한계도 기록: 평가셋 36~50건 (신뢰구간이 겹쳐 구성 간 순위 단정 불가)

**GitHub: https://github.com/Leegijun11/Smishing-guard** <br>

**Tech**<br>
AI: <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"> <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white">
<br>
RAG/DB: <img src="https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge&logoColor=white">
<br>
Validation: <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white">

<hr>

### 자취생 요리 추천

**개인 프로젝트 | 집에 있는 재료·조리도구와 원하는 요리 종류만 고르면, 만들 수 있는 메뉴를 코드로 골라 AI가 레시피를 생성하고 평가까지 해주는 LLM + Multi-Agent + RAG 서비스입니다.**

**핵심 구현**
- 생성 에이전트(요리사)와 평가 에이전트(미식가)를 분리한 Multi-Agent 구조로 LangGraph 기반 State 관리 및 조건부 재생성 사이클 구현
- 카테고리 선택 외에 자연어 문장으로도 레시피를 검색할 수 있도록 RAG 파이프라인 구축: 벡터 검색(카테고리 메타데이터 필터 결합)과 키워드(BM25) 검색의 후보를 한 풀로 모은 뒤, 후보들을 LLM이 실제 설명을 읽고 재랭킹
- 레시피 110개 중 정답 1개를 맞히는 평가를 만들어 Hit@K·MRR을 자동 측정 (무작위면 Hit@1 0.9%). 쿼리 217개는 레시피별로 LLM이 생성하고, 정답 이름·주재료가 들어간 문장은 코드로 걸러 재생성 (레시피 단위로 개발용 97개 / 최종용 120개 분리)
- 벡터 후보 10개 안에 정답이 47%뿐이라는 것이 재랭킹의 한계임을 확인하고 후보 풀 방식으로 바꿔, 최종용에서 Hit@1 36% → 49%, Hit@3 43% → 67%, 후보 안 정답 47% → 78% (1위 적중 쿼리 22개 증가 / 6개 감소)
- 재랭킹 호출의 추론 강도를 최소로 낮춰도 점수가 같은 것을 확인해(12쿼리 파일럿) 출력 토큰 약 1/25, 호출 시간 약 1/7로 절감
- 남은 한계도 기록: 정답을 1개로 정한 엄격한 기준이고, 쿼리를 LLM이 만들어 일부는 정답이 모호함(40개를 직접 확인했을 때 적절 62%). 구성별 1회 실행이라 재실행 변동은 측정하지 못함
- 보유 재료·조리도구와 카테고리/검색 결과에 맞는 레시피 후보를 코드로 매칭하고, 부족한 재료는 대체재 테이블로 인정하는 로직 설계
- 생성된 레시피에 대체재·필수 재료·맵기/굽기 반영 여부를 문자열 검증으로 직접 확인 후 재시도 여부 판단 (미식가 에이전트의 자체 판단에만 의존하지 않도록 설계)
- LLM에게 맡길 판단(레시피 생성·평가·검색 재랭킹)과 코드로 처리할 로직(재고 대조, 조건 분기, 검증, 평가 지표 계산)을 명확히 분리

**GitHub: https://github.com/Leegijun11/home_cook** <br>

**Tech**<br>
BE: <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<br>
FE: <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white">
<br>
AI/RAG: <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white"> <img src="https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge&logoColor=white">


<hr>

### 아이 성장 일기 AI

**프로젝트 한 줄 소개: AI가 아이의 성장 과정을 분석·기록하여 생일마다 "디지털 성장 일기(북)"을 자동 생성해주는 육아 기록 서비스입니다.**

🏆 IBM x RedHat AX Academy 최종 프로젝트 최우수상

**담당 역할 (팀장, 개발보다 기획과 점검 중심)**
- 프로젝트 주제 선정 및 기획 추진
- 프론트엔드 폴더 구조 설계: 기능을 pages / components / services 등으로 나눠 최종 점검 때 확인하기 쉽게 구성
- 백엔드-프론트엔드 API 연동 점검: 요청 값 구조 불일치, 수정본 합친 뒤 깨진 API 등을 확인하고 수정 (수동 점검)
- GitHub Actions → ECR → ArgoCD → EKS 배포 파이프라인(CI/CD) 구성 (Docker·쿠버네티스는 처음 접해 본 수준)

**GitHub(Frontend): https://github.com/Leegijun11/dearbaby-ai-fe** <br>
**GitHub(Backend/Infra): https://github.com/Leegijun11/k8s_backend_final** <br>
**회고: https://myblog73329.tistory.com/104**

**Tech**<br>
BE: <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
<br>
DB: <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<br>
Infra/CI-CD: <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"> <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white">
