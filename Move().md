1. 상황
맵의 타일이 클릭되거나, 다이얼로그 창에서의 이동 버튼이 클릭되어 플레이어가 이동할 때 호출
2. 인자
int place_num
플레이어가 이동하여 도착할 곳의 번호를 받는다
3. 반환
void
4. 기능
pathValid()를 통해 이동가능한 위치인지 확인 후
getCurrentPlayer()를 통해 받은 현재 플레이어의 속성 position을 place_num으로 변경