<img src="assets/banner.png" alt="정확도 97%를 버린 AI 엔지니어. 오승인을 지표로 세우고 3.06%에서 0.13%로 낮췄습니다" width="100%">

**로봇 개발자를 향해 나아가는 AI 엔지니어, 전진만입니다.**<br>
저는 모델보다 채점 기준을 먼저 정합니다.

[LinkedIn](https://www.linkedin.com/in/jinman-jeon/) · [Blog](https://zgzgcode10000.tistory.com/) · [Email](mailto:ggzgcode10000@gmail.com)

### AI · 데이터

<table>
<tr>
<td width="33%" valign="top">
<img src="assets/card_sanjae.png" alt="신속처리 후보 1,000건에 섞인 오승인. 기준 없이 고르면 31건, 승인 확률 99.5% 기준으로 고르면 1건" width="100%">
<h3>오승인, 1,000건에 1건</h3>
<b>산재 신속처리 대상 선별</b><br>
근로복지공단 인턴<br><br>
정확도 97%는 전부 승인으로 찍어도 나오는 숫자였습니다. 그래서 오승인(FP)을 지표로 세우고, 승인 확률 99.5% 이상만 후보로 올렸습니다. 학습에 쓰지 않은 2022년 11만 건에서 잰 결과입니다.
</td>
<td width="33%" valign="top">
<img src="assets/qmento_room.gif" alt="3D 심사장에서 AI 심사위원이 차례로 질문하는 QMento 실전 모드" width="100%">
<h3>54팀 중 3등</h3>
<b>QMento, AI 심사위원</b><br>
SKALA 6인 팀, 검증·테스트 총괄<br><br>
맞는 답을 깎는 AI 심사위원은 믿고 쓸 수 없습니다. 그 오류의 합격선을 더 엄격하게 잡고 측정 전에 고정해, 합격 기준 7개 중 6개를 통과했습니다.
</td>
<td width="33%" valign="top">
<img src="assets/card_solar.png" alt="전남 지도 위 날씨 관측 지점 14곳 중 비중이 남은 5곳. 진도 55%, 고흥 18%, 영광 16%, 보성 6%, 해남 5%" width="100%">
<h3>평균을 버리고, 오차 18%↓</h3>
<b>태양광 예측 논문, KCI 제1저자</b><br>
한림대 APC Lab · <a href="https://doi.org/10.5626/JOK.2025.52.8.688">논문 보기</a><br><br>
전남 14곳의 날씨를 똑같이 평균 내는 대신, 유전 알고리즘으로 곳마다 비중을 찾았습니다. 진도 한 곳이 55%였습니다. 날씨를 평균 낸 LSTM보다 예측 오차(MSE)가 18% 작습니다.
</td>
</tr>
</table>

### 로봇 · 시뮬레이션

로봇이 움직일 세계를 만들고, 제대로 해낼 때까지 다시 가르칩니다.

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

<sub>Python · PyTorch · MuJoCo · Stable-Baselines3 · LightGBM · Hugging Face · FastAPI · Docker · SQL · Godot</sub>
