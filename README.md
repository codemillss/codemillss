<img src="assets/banner.png" alt="결과를 확인하는 기준까지 설계하는 AI 엔지니어. 산재 신청을 가려낸 PoC가 공단의 AI 신속분류로 이어졌습니다" width="100%">

**AI 엔지니어 전진만입니다.**<br>
제안 발표 질의응답 연습 서비스 QMento에서 AI 파트를 이끌며 RAG 검색, 멀티 에이전트, LLM 평가 체계를 설계하고 구현했습니다.

[LinkedIn](https://www.linkedin.com/in/jinman-jeon/) · [Blog](https://zgzgcode10000.tistory.com/) · [Email](mailto:ggzgcode10000@gmail.com)

### AI · 데이터

<table>
<tr>
<td width="33%" valign="top">
<img src="assets/qmento_room.gif" alt="3D 심사장에서 AI 심사위원이 차례로 질문하는 QMento 실전 모드" width="100%">
<h3>AI 심사위원과 연습하는<br>제안 발표 질의응답</h3>
<b>QMento</b> · SKALA 프로젝트 우수상<br>
6인 팀, AI 파트 리드<br><br>
제안서를 올리면 심사위원 5명이 음성으로 되묻고 채점합니다. 제안서 전체는 발표 전에 읽고, 답하는 동안에는 위원들이 동시에 판단하게 설계했습니다. 꼬리질문 20개 중 17개가 답의 빈틈을 짚었습니다.
</td>
<td width="33%" valign="top">
<img src="assets/card_sanjae.png" alt="승인 확률 모델 PoC가 공단의 AI 신속분류로 이어짐. 전담팀과 함께 운영한 뒤 사고 산재 평균 처리 기간이 11.9일에서 8.7일로 줄었다는 공단 발표" width="100%">
<h3>산재 신청<br>신속 처리 분류 모델</h3>
<b>산재Pass</b> · 근로복지공단 인턴<br>
전처리 · 평가 지표 · 승인 확률 모델<br><br>
빨리 처리해도 될 신청을 먼저 가려내는 PoC를 만들었고, 공단의 AI 신속분류로 이어졌습니다. 전담팀과 함께 운영한 뒤 사고 산재의 평균 처리 기간이 11.9일에서 8.7일로 줄었습니다(공단 발표).
</td>
<td width="33%" valign="top">
<img src="assets/card_solar.png" alt="우리나라 지도에서 전남을 확대해, 날씨 관측 지점 14곳을 도시마다 다른 비중으로 합친 모습을 원 크기로 보여 주는 그림" width="100%">
<h3>도시마다 다른 날씨를<br>살린 발전량 예측</h3>
<b>태양광 발전량 예측</b> · KCI 논문 제1저자<br>
한림대 APC Lab · <a href="https://doi.org/10.5626/JOK.2025.52.8.688">논문 보기</a><br><br>
날씨를 평균 내면 도시의 차이가 사라집니다. 도시마다 시간 흐름을 따로 압축하고, 유전 알고리즘으로 찾은 비중으로 합치는 구조를 설계했습니다.
</td>
</tr>
</table>

### 이렇게 판단했습니다

| 고민한 지점 | 결정 | 이유 |
|---|---|---|
| 심사위원 5명을 어떻게 부를까 | 따로, 동시에 부름 | 서로 기다리지 않아 위원이 늘어도 가장 늦은 한 명만큼만 걸립니다. 나온 질문은 코드가 인용과 숫자를 확인해, 근거 없는 질문을 걸러 냅니다 |
| GraphRAG를 넣을까 | 넣지 않음 | 첫 시험은 87% 대 59%로 앞섰지만, 문항을 그 그래프에서 뽑은 편향을 찾았습니다. 새 문항 232개로 다시 재니 76%로 같거나 73%에서 70%로 낮았습니다 |
| 놓친 답을 어떻게 찾을까 | 넣는 줄의 순서를 바꿈 | 맞는 문단을 찾고도 정답 줄이 잘리고 있었습니다. 발표자의 말과 겹치는 줄부터 넣어, 근거에 정답이 든 비율이 77%에서 98%가 됐습니다 |
| 같은 일이 다르게 적힌 판정서 | 표준 직업 분류로 묶음 | '환경미화원'과 '화장실 청소'가 서로 검색되지 않았습니다. 라벨 체계를 설계해, 같은 직종의 다른 사례를 찾을 수 있는 비율이 27.0%에서 97.4%가 됐습니다 |

### 논문 · 수상

| 시기 | 이름 | 발행 · 수여 |
|---|---|---|
| 2025.08 | <a href="https://doi.org/10.5626/JOK.2025.52.8.688">태양광 발전량 예측 논문</a> 제1저자 게재 | 정보과학회논문지 52(8), KCI |
| 2026.12 | SKALA 프로젝트 우수상 (QMento) | SK주식회사 AX · 팀 6명 · 판교캠퍼스 54팀 중 3등 |
| 2024.11 | 한림 AI 경진대회 동상 | 한림대학교 SW중심대학 사업단 · 개인 |
| 2023.12 | 근로복지연구원장 표창 | 근로복지공단 근로복지연구원 · 인턴십 참여자 15명 공동 |
| 2023.12 | 미래내일 일경험사업 우수 프로젝트 공모전 장려상 | 대한상공회의소 회장 · 팀 |

### 로봇 · 시뮬레이션

성공 기준을 정하고, 화면에서 확인한 문제를 다시 고치게 합니다. 코드는 AI 코딩 도구로 구현했습니다.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/codemillss/pre_worldmodel"><img src="assets/push_race.gif" alt="같은 부품을 규칙은 30초에도 못 맞추고 학습 모델은 5초에 맞추는 비교 영상" width="100%"></a>
<h3>30초에도 못 끝낸 일을,<br>5초에 끝냈습니다</h3>
<b><a href="https://github.com/codemillss/pre_worldmodel">pre_worldmodel</a></b><br>
부품 정렬 · 학습 동역학<br><br>
0.5초 앞을 128가지로 내다보고 가장 나은 움직임을 고릅니다. 규칙이 30초 안에 못 끝낸 회전 조건 2개를 4.9~7.4초에 맞췄습니다. 다음 과제는 안정성입니다. 전체 성공률은 아직 규칙이 높습니다.
</td>
<td width="33%" valign="top">
<a href="https://github.com/codemillss/baseball_game"><img src="assets/batting.gif" alt="허리 높이의 공을 두 팔로 치는 휴머노이드" width="100%"></a>
<h3>안 넘어지는 로봇에서,<br>제대로 치는 로봇으로</h3>
<b><a href="https://github.com/codemillss/baseball_game">baseball_game</a></b><br>
휴머노이드 타격 · 강화학습<br><br>
넘어짐은 0건인데, 영상 속 로봇은 무릎 높이의 공을 한 팔로 치고 있었습니다. 공 높이와 왼팔 제어를 바로잡아, 두 발로 서서 허리 높이의 공을 두 팔로 칩니다.
</td>
<td width="33%" valign="top">
<a href="https://sim2seoul-play-20261025-e7d4.rocky-lily-7307.chatgpt.site"><img src="assets/seoul.png" alt="3D로 옮긴 서울 시청과 서울도서관" width="100%"></a>
<h3>브라우저를 열면,<br>서울 시청 앞입니다</h3>
<b><a href="https://github.com/codemillss/Sim2Seoul">Sim2Seoul</a></b><br>
걸어 다니는 3D 서울 · <a href="https://sim2seoul-play-20261025-e7d4.rocky-lily-7307.chatgpt.site">지금 걸어 보기</a><br><br>
월드모델을 실험할 환경을 직접 짓고 싶었습니다. 공개 지도 데이터로 시청과 덕수궁 일대를 실제 축척으로 옮기고, 보이는 땅과 밟는 땅을 한 데이터에서 만들었습니다.
</td>
</tr>
</table>

<sub>Python · SQL · LangGraph · FastAPI · RAG(BM25 · 임베딩 · RRF) · PyTorch · Hugging Face · LightGBM · XGBoost · MuJoCo · Stable-Baselines3</sub>
