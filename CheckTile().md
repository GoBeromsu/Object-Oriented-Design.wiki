<h4>void CheckTile()</h4>
<br>
<h3>상황</h3>
다른 이벤트의 결과로 플레이어의 위치가 바뀌었을 때, 도착지에 몬스터, 차원문 등이 있는지 확인하고 그에 따른 결과를 도출하기 위해 호출
<h3>인자</h3>
void
<h3>반환</h3>
void
<h3>기능</h3>
도착지에 몬스터가 있을 경우 GenerateMonsterFight() 호출<br>
도착지에 차원문이 있을 경우 PortalClose()호출<br>
도착지가 병원일 경우 Hospital() 호출<br>
도착지가 정신병원일 경우 Mospital() 호출<br>
도착지가 상점일 경우 Merchant() 호출