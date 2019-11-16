<b>int health</b>:보스의 체력<br>
<b>int requireVal</b>:보스와 전투 시 보스에게 데미지를 입히기위한 주사위 요구값<br>
(보스는 주사위를 굴리지 않고 정해진 절대 수치만큼 피해를 준다)<br>
<b>int damage</b>:보스가 플레이어에게 주는 데미지<br>
<b>int damageType</b>:데미지 타입. 1->체력, 2->정신력<br>
(보스의 데미지 타입은 매 공격마다 랜덤으로 바뀐다)<br>
<b>String name</b>:보스 이름<br>
<br>
<h3 style="font-weight:bold">보스 세부사항(3종류)</h3>
<h4>-크툴루</h4>
health=9<br>
requireVal=5<br>
damage=3<br>
damageType=1,2<br>
<h4>-니알라토텝</h4>
health=6<br>
requireVal=6<br>
damage=3<br>
damageType=1,2<br>
<h4>-아자토스</h4>
health=0<br>
requireVal=0<br>
damage=0<br>
damageType=0<br>
monsterResult=0<br>
(아자토스는 보스 전투화면으로 넘어가는 조건을 달성시 게임 패배)