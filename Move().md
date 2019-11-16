<h4>void Move(int place_num)</h4>
<br>
<h3>상황</h3>
맵의 타일이 클릭되거나, 다이얼로그 창에서의 이동 버튼이 클릭되어 <b>플레이어가 이동할 때</b> 호출
<h3>인자</h3>
int place_num<br>
플레이어가 이동하여 도착할 곳의 번호를 받는다
<h3>반환</h3>
void
<h3>기능</h3>
pathValid()를 통해 이동가능한 위치인지 확인 후<br>
getCurrentPlayer()를 통해 받은 현재 플레이어의 속성 position을 place_num으로 변경