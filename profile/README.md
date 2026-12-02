<div align="center">

<img src="https://raw.githubusercontent.com/DigiMan-Hackathon-2026/.github/main/profile/images/kuritomo-hero.png" width="100%" alt="서울 골목 끝 클리닉 앞에서 손을 흔드는 クリとも 마스코트">

# クリとも

**사진 한 장으로 한국의 클리닉과 처방약을 확인하는 일본인 여행객용 LINE 봇**

DigiMan Hackathon 2026 「서울에 있는 일본인을 기쁘게 해 주세요」 출품작

<sub>현재 해커톤 개발이 진행 중이며, 기획 및 아키텍처는 구현 과정에서 일부 변경될 수 있습니다.</sub>

**한국어** · [日本語](https://github.com/DigiMan-Hackathon-2026/.github/blob/main/profile/README.ja.md)

</div>

## LINE에서 써 보기

<div align="center">

<a href="https://lin.ee/ZTiO4l3"><img src="https://raw.githubusercontent.com/DigiMan-Hackathon-2026/.github/main/profile/images/line-qr.png" width="180" alt="クリとも LINE 친구 추가 QR 코드"></a>

LINE 앱으로 QR 코드를 스캔하거나, 모바일에서 [친구 추가 링크](https://lin.ee/ZTiO4l3)를 눌러 クリとも를 친구로 추가해 주세요.

</div>

## 기술 스택

LINE 앱은 LINE Messaging API, Node.js, TypeScript, Next.js로 만들고 AWS 서울 리전(ECS, SQS, RDS PostgreSQL)에서 운영합니다. 백엔드와 AI 파이프라인은 Python, FastAPI, VLM/OCR, LightGBM, CatBoost, Qdrant, Gemini, Claude를 중심으로 구성했습니다.

![LINE](https://img.shields.io/badge/LINE_Messaging_API-06C755?logo=line&logoColor=white&style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white&style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white&style=flat-square) ![AWS](https://img.shields.io/badge/AWS_ECS_%2F_SQS_%2F_RDS-232F3E?&style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=flat-square) ![VLM / OCR](https://img.shields.io/badge/VLM_%2F_OCR-555555?&style=flat-square) ![Apple Vision / Tesseract](https://img.shields.io/badge/Apple_Vision_%2F_Tesseract-555555?&style=flat-square) ![LightGBM](https://img.shields.io/badge/LightGBM-EB5E28?&style=flat-square) ![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?&style=flat-square) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black&style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white&style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?logo=qdrant&logoColor=white&style=flat-square) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white&style=flat-square) ![Claude](https://img.shields.io/badge/Claude-D97757?logo=anthropic&logoColor=white&style=flat-square)

## 프로젝트 배경

짧은 일정으로 서울을 찾아 피부·미용 시술을 받는 일본인 여행객은 방문 전과 후, 두 번의 정보 공백을 마주합니다. 시술 전에는 SNS 광고나 예약 페이지에서 접한 클리닉이 실제로 정식 개설 신고된 의료기관인지, 보건복지부에 등록된 외국인환자 유치기관인지 일본어 환경에서 직접 확인할 방법이 마땅치 않습니다. 시술을 마친 뒤에도 마찬가지입니다. 약국에서 건네받은 약봉투와 상자에는 한국어만 적혀 있어, 내가 먹는 약이 어떤 성분이고 무엇을 조심해야 하는지 파악하기 어렵습니다.

クリとも는 별도의 앱을 설치하거나 복잡한 메뉴를 찾아 들어갈 필요 없이, 평소 쓰는 LINE 채팅방에 광고 캡처나 약 사진을 보내는 것만으로 이 문제를 해결하고자 합니다. 전송된 이미지에서 핵심 정보를 읽어 국내 공공 데이터와 대조한 뒤, 여행객이 바로 이해할 수 있는 일본어 결과 카드로 정리해 돌려줍니다.

## 우리가 지키는 데이터 원칙

의료와 의약품 정보는 잘못된 안내가 곧바로 건강상의 위험으로 이어질 수 있기 때문에, 모델의 추측이나 과잉 해석을 배제하는 방향으로 시스템을 설계했습니다.

クリとも는 특정 병원이나 의약품을 추천하거나 평가하지 않으며, 의료적 진단이나 위법 여부도 판정하지 않습니다. 건강보험심사평가원, 한국보건산업진흥원, 식품의약품안전처 등 공식 기관의 공공 데이터에 등재된 사실을 전달합니다. 이때 공식 데이터로 확인된 사실과 확인할 수 없는 영역을 명확히 나눠 보여 줍니다. 예를 들어 외국인환자 유치기관 등록 여부는 공식 데이터로 확인해 주지만, 현장의 일본어 통역 상주 여부나 시술 품질, 최종 결제 금액은 확인되지 않은 항목으로 선을 긋습니다.

안내 카드에는 데이터의 출처 기관과 기준일을 함께 밝히는 것을 원칙으로 합니다. 같은 이름의 병원이나 함량만 다른 동일 제품군처럼 매칭 결과가 애매할 때는 임의로 하나를 단정 짓지 않고, 후보를 제시해 사용자가 직접 고르도록 합니다. 판독할 수 없는 사진이나 명단에 없는 항목은 '확인 불가'로 분명하게 안내합니다. 최종적인 복용과 시술 판단은 현장의 의사와 약사에게 맡긴다는 원칙을 모든 응답의 전제로 둡니다.

## 이용 흐름과 작동 방식

<img src="https://raw.githubusercontent.com/DigiMan-Hackathon-2026/.github/main/profile/images/flow-ko.png" width="100%" alt="이용 흐름">

사용자의 여정은 크게 시술 전 클리닉 확인과 시술 후 의약품 확인으로 이어집니다. 클리닉 광고나 예약 확인 화면을 채팅방에 보내면 의료기관명, 소재지 주소, 진료 분야, 개설일, 외국인환자 유치기관 등록 여부가 담긴 안심 정보 카드를 받아볼 수 있습니다. 확인된 클리닉에 방문을 문의하고 싶다면, AI 전화를 받기로 동의한 병원에 한해 AI 통역 전화로 대신 물어볼 수 있습니다. 시술 후 약국에서 받은 약봉투나 약 상자를 촬영해 보내면, 각 약의 주성분과 효능·효과, 복용 시 주의사항이 일본어로 전달됩니다. 안내를 받은 뒤 "임신 중에도 복용할 수 있나요?"처럼 궁금한 점을 물어보면, 해당 의약품의 공식 허가문서를 검색해 근거를 바탕으로 답변합니다.

이 과정에서 시스템은 인식 정확도에 따라 네 가지 상태로 응답을 나눕니다. 공식 데이터의 한 항목과 정확히 매칭되면 바로 결과 카드를 보내고, 유사한 이름이나 함량 차이로 여러 후보가 잡히면 선택지를 띄워 확인을 요청합니다. 공식 명단에서 찾을 수 없거나 신뢰도 기준에 미치지 못하면 추측하지 않고 미확인 카드를 보내며, 빛 번짐이나 낮은 해상도로 글자를 읽을 수 없으면 재촬영을 요청합니다.

## 역할 분담과 저장소

전체 서비스는 사용자 접점, 엔티티 매칭, 도메인 데이터 처리라는 세 개의 레이어로 나뉘고, 레이어와 모듈마다 담당자가 있습니다. 세 서비스 모듈은 [kuritomo](https://github.com/DigiMan-Hackathon-2026/kuritomo) 저장소에 커밋 이력째 하나로 모아 두었습니다.

| 영역 | 담당 | 저장소 | 상태 |
|---|---|---|---|
| 사용자 흐름 · UI/UX | 유예은 | — | 대화 흐름과 화면 설계 |
| Layer 1 · 대화 인터페이스와 운영 | 이상무 | [line-agent](https://github.com/DigiMan-Hackathon-2026/line-agent) | AWS 서울 리전 분산 운영 중 |
| Layer 2 · 인식 및 엔티티 매칭 | 허민영 | [chikumyeon-matching](https://huggingface.co/chikumyeon-team/chikumyeon-matching) | 매칭 모델 v1.2.1 연동 |
| Layer 3 · 클리닉 정보 | 한시온 | [kurinikku](https://github.com/DigiMan-Hackathon-2026/kurinikku) (비공개) | API 구현, 매칭 모델 연동 |
| Layer 3 · 의약품 정보 | 최도일 | [kusuri](https://github.com/DigiMan-Hackathon-2026/kusuri) (비공개) | API 구현, LINE 연동 |
| 통합 저장소 | 한시온 | [kuritomo](https://github.com/DigiMan-Hackathon-2026/kuritomo) (비공개) | 세 모듈 통합 |
| 개발 도구 | 임종훈 | [line-stack](https://github.com/DigiMan-Hackathon-2026/line-stack) (비공개) | 팀 시범 운영 |

### 사용자 흐름 · UI/UX (유예은)

여행객이 LINE 채팅방 안에서 헤매지 않도록 사진을 보내고, 결과 카드를 읽고, 후보를 고르고, 다시 질문하는 사용자 흐름과 화면(UI/UX)을 설계합니다.

### Layer 1 · 대화 인터페이스와 운영 (이상무)

사용자가 직접 만나는 LINE 앱입니다. Webhook으로 이미지와 텍스트 메시지를 받아 각 모듈에 넘기고, 처리 결과를 일본어 안내 메시지와 버튼으로 보여 줍니다. 사진의 글자는 클리닉·의약품 모듈의 VLM으로 읽고, 실패하면 Apple Vision 또는 Tesseract로 직접 읽습니다.

운영 환경은 AWS 서울 리전에서 Webhook(web), 사진 처리(worker), 통화·관리자 화면(call) 세 개의 ECS 서비스로 나뉘어 각각 따로 늘고 줄어듭니다. web이 LINE 이벤트를 SQS FIFO 큐에 넣으면 두 가용 영역에 나뉜 worker가 꺼내 처리하고, 데이터베이스는 Multi-AZ RDS를 씁니다. 확인된 클리닉에 KAT로 AI 통역 전화를 거는 기능과, 전화 번호부·통화 기록·LINE 발송량을 관리하는 관리자 대시보드도 이 저장소에 있습니다.

### Layer 2 · 인식 및 엔티티 매칭 (허민영)

이미지 속 일본어·영문 병원명이나 한국어 약품명을 국내 공식 명단의 표준 명칭과 연결하는 핵심 파이프라인입니다. 사진에서 추출한 텍스트를 받아, 병원은 LightGBM, 약은 CatBoost 기반 모델로 후보를 압축하고 매칭 확률을 계산합니다. 이 확률에 따라 단일 확정, 후보 제시, 미확인 여부를 정합니다. Hugging Face에 올라가 있는 모델은 모두 허민영 님이 만들었고, 각 모듈은 공개 저장소의 버전을 고정해 같은 결과가 나오도록 사용합니다.

### Layer 3 · 클리닉 정보 (한시온)

`kurinikku` 저장소는 광고 사진이나 읽어 낸 글자를 받아 매칭 모델로 클리닉을 찾고, 안심 정보 카드를 돌려줍니다. 광고에는 일본어·영어 이름만 있고 공식 명단에는 한국어 이름만 있어서, 그 사이를 이어 주고 카드의 이름과 주소를 일본어로 번역합니다. 매칭 모델에 장애가 생기면 공공데이터로 만든 SQLite 명단에서 직접 찾습니다. 건강보험심사평가원의 의료기관 정보와 한국보건산업진흥원의 외국인환자 유치기관 현황을 바탕으로 합니다.

한시온 님은 세 모듈(line-agent, kurinikku, kusuri)을 커밋 이력째 모은 통합 저장소 `kuritomo`도 맡고 있습니다.

### Layer 3 · 의약품 정보 (최도일)

`kusuri` 저장소는 Python(FastAPI) API 서버와 LINE 봇 연동용 TypeScript 클라이언트(`clients/line-bot`)로 구성되어 있습니다. 식약처 의약품 허가정보를 바탕으로 약품명 목록을 표준 성분과 품목코드로 연결하고(`/v1/drug/prescription`), 약의 효능과 주의사항을 일본어로 번역해 제공합니다(`/v1/drug/info`). 약 포장 사진을 받아 Gemini로 이름을 읽는 경로(`/v1/drug/photo`)도 있습니다. 후속 질문(`/v1/drug/ask`)에는 Qdrant 벡터 DB(`embeddinggemma`)와 Gemini를 결합한 RAG 파이프라인으로 허가문서 원문을 근거 삼아 답변합니다.

### 개발 도구 (임종훈)

`line-stack` 저장소에는 Claude Code 에이전트가 실제 Android 기기의 LINE 화면에서 봇의 답장을 확인한 뒤에 작업을 완료하도록 하는 개발 플러그인과 테스트용 봇(`hello-bot`)이 담겨 있습니다.

2026년 11월 22일 초기 기획 회의 때 아이디어를 검증하려고 만든 프로토타입은 [idea](https://github.com/DigiMan-Hackathon-2026/idea) 저장소에 보관되어 있습니다.

## 문서

기획·회의·조사 문서의 원문은 [팀 노션](https://app.notion.com/p/digiman-hackerthon-420ac708f27580199ef4f2b8eeb36591)에서 관리하고, 요약본 PDF는 [docs](https://github.com/DigiMan-Hackathon-2026/docs) 저장소에 모아 두었습니다. 전체 목록은 docs 저장소의 README에 있습니다.

| 구분 | 문서 |
|---|---|
| 제품 | [PRD](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/기획안/Doc2.1_KuriTomo_PRD.pdf) · [TRD](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/기획안/Doc2.2_KuriTomo_TRD.pdf) · [최종 아이디어 도출 과정](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/기획안/Doc2.3_KuriTomo_Idea_Process.pdf) · [UX 기획안](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/기획안/Doc2.7_UX_Plan.pdf) |
| 모듈·모델 | [쿠스리 모듈 기획안](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/기획안/Doc2.4_Kusuri_Module_Plan.pdf) · [매칭 모델 1차 개발안](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/기획안/Doc2.5_Model_Plan.pdf) · [매칭 모델 최종 보고서](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/기획안/Doc2.6_Model_Final_Report.pdf) · [매칭 모델 입력 명세](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/기획안/Doc2.9_Model_Input_Spec.pdf) · [약봉투 마스킹(LIFF)](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/기획안/Doc2.8_LIFF_Masking.pdf) |
| 사업 | [クリとも 뷰티 사업기획안](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/사업기획안/쿠리토모_뷰티_사업기획안_최종.pdf) |
| 사용자 조사 | [서울 경험 설문·인터뷰 통합 정리 (히어링 5명)](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/인터뷰/서울%20경험%20설문·인터뷰%20통합%20정리%20%28히어링%205명%29.pdf) |
| 회의록 | 기획 [1차](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/회의문서/기획1차_회의록_2026-11-20.pdf) · [2차](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/회의문서/기획2차_회의록_2026-11-21.pdf) · [3차](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/회의문서/기획3차_회의록_2026-11-22.pdf) · [4차](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/회의문서/기획4차_회의록_2026-11-24.pdf) · [5차](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/회의문서/기획5차_회의록_2026-11-25.pdf) · [6차](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/회의문서/기획6차_회의록_2026-11-26.pdf), 개발 [1차](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/회의문서/개발1차_회의록_2026-11-27.pdf) · [2차](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/韓国語/회의문서/개발2차_회의록_2026-11-28.pdf) |

## 팀

<img src="https://raw.githubusercontent.com/DigiMan-Hackathon-2026/.github/main/profile/images/kuritomo-mascot.png" width="140" align="right" alt="クリとも 마스코트">

이 프로젝트는 최도일 팀장을 포함해 총 6명의 팀원이 함께 만들어가고 있습니다.

| 이름 | GitHub | 역할 |
|---|---|---|
| 최도일 (팀장) | [@novvvv](https://github.com/novvvv) | 팀 총괄, 의약품 모듈(kusuri), 조직 소개 문서 |
| 한시온 | [@zionhann](https://github.com/zionhann) | 클리닉 모듈(kurinikku), 통합 저장소(kuritomo) |
| 이상무 | [@sangmu1126](https://github.com/sangmu1126) | LINE 앱(line-agent), AWS 운영 |
| 임종훈 | [@ImJongHoon](https://github.com/ImJongHoon) | 개발 도구(line-stack) |
| 허민영 | [@Moomooti](https://github.com/Moomooti) | 매칭 모델(Hugging Face) |
| 유예은 | | 사용자 흐름, UI/UX |
