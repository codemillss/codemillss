<img src="assets/banner.png" alt="정확도 97%를 버린 AI 엔지니어. 오승인을 지표로 세우고 3.06%에서 0.13%로 낮췄습니다" width="100%">

**AI 엔지니어 전진만입니다.**<br>
입찰 발표 연습 서비스 QMento에서 AI 파트를 이끌며 RAG 검색, 멀티 에이전트, LLM 평가 체계를 설계하고 구현했습니다.

[LinkedIn](https://www.linkedin.com/in/jinman-jeon/) · [Blog](https://zgzgcode10000.tistory.com/) · [Email](mailto:ggzgcode10000@gmail.com)

### AI · 데이터

<table>
<tr>
<td width="33%" valign="top">
<img src="assets/qmento_room.gif" alt="3D 심사장에서 AI 심사위원이 차례로 질문하는 QMento 실전 모드" width="100%">
<h3>AI 심사위원과 연습하는<br>입찰 발표 서비스</h3>
<b>QMento</b> · SKALA 프로젝트 우수상<br>
6인 팀, AI 파트 리드<br><br>
심사위원 5명이 제안서를 근거로 묻고 채점합니다. LLM은 등급과 근거만 고르고, 점수는 코드가 계산하게 설계했습니다. 사람 3명의 채점과 한 등급 이내로 81.3% 일치합니다.
</td>
<td width="33%" valign="top">
<img src="assets/card_sanjae.png" alt="신속처리 후보 1,000건에 섞인 오승인. 기준 없이 고르면 31건, 승인 확률 99.5% 기준으로 고르면 1건" width="100%">
<h3>산재 신청<br>신속 처리 분류 모델</h3>
<b>산재Pass</b> · 근로복지공단 인턴<br>
전처리 · 평가 지표 · 승인 확률 모델<br><br>
빨리 처리할 후보에 섞인 불승인 비율을 3.06%에서 0.13%로 낮췄습니다. 이후 공단이 AI 신속분류와 전담팀을 함께 운영하며, 사고 산재의 평균 처리 기간이 11.9일에서 8.7일로 줄었습니다(공단 발표).
</td>
<td width="33%" valign="top">
<img src="assets/card_solar.png" alt="전남 지도 위 날씨 관측 지점 14곳 중 비중이 남은 5곳. 진도 55%, 고흥 18%, 영광 16%, 보성 6%, 해남 5%" width="100%">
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
| GraphRAG를 넣을까 | 넣지 않음 | 첫 시험은 87% 대 59%로 앞섰지만, 문항을 그 그래프에서 뽑은 편향을 찾았습니다. 새 문항 232개로 다시 재니 76%로 같거나 73%에서 70%로 낮았습니다 |
| 놓친 답을 어떻게 찾을까 | 넣는 줄의 순서를 바꿈 | 맞는 문단을 찾고도 정답 줄이 잘리고 있었습니다. 발표자의 말과 겹치는 줄부터 넣어, 근거에 정답이 든 비율이 77%에서 98%가 됐습니다 |
| 같은 일이 다르게 적힌 판정서 | 표준 직업 분류로 묶음 | '환경미화원'과 '화장실 청소'가 서로 검색되지 않았습니다. 라벨 체계를 설계해, 같은 직종의 다른 사례를 찾을 수 있는 비율이 27.0%에서 97.4%가 됐습니다 |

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
