<img src="assets/banner.png" alt="이족 로봇 타격 · 부품 정렬 · 서울 3D 시뮬레이션" width="100%">

## 전진만 · Jinman Jeon

**로봇 개발자를 향해 가는 AI 엔지니어**입니다. MuJoCo로 로봇을 시뮬레이션하고, 강화학습으로 가르칩니다.
시뮬레이션에서 성공처럼 보이는 장면이 정말 일을 해낸 것인지, 성공 기준부터 다시 세우고 재는 편입니다.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jinman--jeon-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jinman-jeon/)
[![Blog](https://img.shields.io/badge/Blog-tistory-000000?style=flat-square&logo=tistory&logoColor=white)](https://zgzgcode10000.tistory.com/)
[![Email](https://img.shields.io/badge/Email-ggzgcode10000%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ggzgcode10000@gmail.com)

---

### 🤖 로봇 · 시뮬레이션

| 프로젝트 | 한 일 | 결과 |
|---|---|---|
| [**baseball_game**](https://github.com/codemillss/baseball_game)<br><sub>이족 로봇 야구 · MuJoCo · PPO</sub> | 19개 관절 이족 로봇(H1)의 타격 강화학습. 배트에 닿기만 해도 성공으로 세던 판정을 ‘공이 앞으로 나갔는가’로 바꿈 | 성공률 98%였지만 실제 앞으로 간 타구 0% → 판정 수정 뒤 **50번 중 48번** |
| [**pre_worldmodel**](https://github.com/codemillss/pre_worldmodel)<br><sub>부품 정렬 · MuJoCo · 학습 동역학</sub> | 성공을 ‘닿음’이 아니라 ‘다음 장치로 넘길 수 있음’으로 정의하고 예측 · 행동 선택 · 실제 넘기기를 따로 측정 | 학습 없는 규칙 **67%** vs 학습 모델 **36%** — 부정 결과도 그대로 보고 |
| [**Sim2Seoul**](https://github.com/codemillss/Sim2Seoul)<br><sub>서울 3D · Godot · 공개 공간정보</sub> | 덕수궁 · 시청 일대를 걷고 건물 · 옥상까지 오르는 3D 세계. 화면 · 충돌 · 높이 조회를 같은 지형 데이터에서 만듦 | 지형 검사 **26/26**, 처음 받는 데이터 **약 33%↓** |

### 📊 AI · 데이터

| 프로젝트 | 한 일 | 결과 |
|---|---|---|
| **QMento** · AI 심사위원 모의 질의응답<br><sub>SKALA 4기 팀 6명 · Data 담당 · 2026</sub> | 채점 LLM을 기준표 13항목 등급 분류로 설계하고, 정답을 먼저 정한 골든셋으로 단계마다 검증 | 답의 순서 **30쌍 중 29쌍** 바르게 채점 · **최종 프로젝트 입상** |
| **산재Pass** · 근로복지공단 AI 인턴<br><sub>팀 5명 · LightGBM · 2023</sub> | 정확도 대신 되돌릴 수 없는 ‘잘못 승인’을 핵심 지표로 실무자와 합의 | 잘못 승인 **2,547 → 52건** |
| **유사 판정서 추천** · 근로복지공단<br><sub>팀 5명 · BERT · 2023–24</sub> | 직종 표기 807가지를 표준 직종 97개 기준으로 정리, 8.7만 건에 직종 부여 | 실무자 선택과 **5건 중 4건** 일치 |
| **태양광 발전량 예측** · KCI 제1저자<br><sub>APC Lab · LSTM · 유전 알고리즘 · 2024</sub> | 도시별 시간 패턴은 LSTM으로, 도시별 중요도는 유전 알고리즘으로 찾음 | 평균 방식 대비 오차 **약 25%↓** |

### 🛠 Skills

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-1F6FEB?style=flat-square)
![Stable-Baselines3](https://img.shields.io/badge/Stable--Baselines3-555555?style=flat-square)
![Godot](https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![LightGBM](https://img.shields.io/badge/LightGBM-9ACD32?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

### 📄 Paper · Awards

- **전진만**, 최종환. 「태양광 발전량 예측을 위한 유전자 알고리즘 기반의 다중 지역 기상 데이터 최적화 기법 연구」. 정보과학회논문지 52(8), 688–699, 2025. [DOI](https://doi.org/10.5626/JOK.2025.52.8.688)
- SKALA 4기 최종 프로젝트 입상 · QMento (2026.12)
- 한림 AI 경진대회 동상 · 잉크로 오염된 문서 이미지 복원(U-Net) (2024.11)
- 미래내일 일경험사업 우수 프로젝트 장려상 · 대한상공회의소 (2023.12)
- 근로복지연구원장 표창 (2023.12)

<sub>한림대학교 데이터테크 · 빅데이터(복수전공) 졸업 · SK AX SKALA 4기 · ADsP · SQLD</sub>

<a href="https://www.gitanimals.org/en-US?utm_medium=image&utm_source=codemillss&utm_content=farm"><img src="https://render.gitanimals.org/farms/codemillss" width="600" height="300" /></a>
