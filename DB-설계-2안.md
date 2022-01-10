#### Player(선수) 테이블

변경 내용
- 삭제
  - id에 의존하는 컬럼 : img_src class_id
- 수정
  - list_img_src -> is_list_spid_img_src : 인벤이미지(선수리스트에 사용)는 spid 또는 pid를 경로로 가짐

| 컬럼명               | 내용                                         | 타입(자바) | 비고 |
| -------------------- | -------------------------------------------- | ---------- | ---- |
| spid                 | spid(피파 api의 선수 고유식별번호 -> 이미지) | Long       | p.k  |
| ovr                  | 오버롤                                       | Integer    |      |
| pay                  | 급여                                         | Integer    |      |
| name                 | 선수명                                       | String     |      |
| is_list_spid_img_src | 선수리스트의 선수이미지가 spid인가/pid인가   | Boolean    |      |



#### position 테이블

>주의 : 인벤의 position_id와, 피파4 api의 position_id가 다름

| 컬럼명 | 내용     | 타입(자바) | 비고          |
| ------ | -------- | ---------- | ------------- |
| id     |          | Long       | p.k           |
| name   | 포지션명 | String     | ST, CB 같은거 |



#### prefered_position(선호포지션) 테이블(player - position 관계 테이블) 

| 컬럼명      | 내용          | 타입(자바) | 비고 |
| ----------- | ------------- | ---------- | ---- |
| id          |               | Long       | p.k  |
| player_id   | player의 id   | Long       | f.k  |
| position_id | position의 id | Long       | f.k  |



#### club(구단) 테이블

> 현 소속 및 역대 소속 구단 모두 포함, 선수가 언제동안 클럽에 소속되었는지는 표시하지 않을 것임

| 컬럼명 | 내용   | 타입(자바) | 비고 |
| ------ | ------ | ---------- | ---- |
| id     |        | Long       | p.k  |
| name   | 클럽명 | String     |      |



#### club_career 테이블 (player - club 관계 테이블)

> 선수와 클럽을 연결

| 컬럼명    | 내용        | 타입(자바) | 비고 |
| --------- | ----------- | ---------- | ---- |
| id        |             | Long       | p.k  |
| player_id | player의 id | Long       | f.k  |
| club_id   | club의 id   | Long       | f.k  |



#### season 테이블

| 컬럼명 | 내용     | 타입(자바) | 비고              |
| ------ | -------- | ---------- | ----------------- |
| id     |          | Long       | p.k               |
| name   | 클래스명 | String     | ex) nhd, icon, .. |

