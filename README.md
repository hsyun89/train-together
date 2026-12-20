# Train Together: 운동일지와 운동 모임

운동 기록을 **계층형(트리) 구조**로 원하는 만큼 아래로 이어 쓰는 운동일지와, 같이 운동할 사람을 모으는 모임 게시판입니다.
2019년 3인 팀 프로젝트입니다(팀장 윤현수).

![운동일지](docs/training-log.png)

## 왜 만들었나

운동 앱은 종목, 세트, 무게를 칸마다 따로 골라 넣어야 해서 기록하기가 번거로웠습니다.
메모장처럼 빠르게 쓰면서도 연도 → 루틴 → 날짜 → 종목 → 메모처럼 묶어서 보고, 필요 없는 기간은 접어 둘 수 있는 운동일지를 직접 만들었습니다.

## 핵심: 계층형 DB 설계

깊이가 정해지지 않은 트리를 테이블 하나(`train`)에 저장합니다. 각 행은 세 값으로 트리 안의 자리를 가집니다.

| 컬럼 | 뜻 |
|---|---|
| `originNo` | 어느 최상위 항목(트리)에 속하는지 |
| `groupOrd` | 그 트리 안에서 위에서부터의 순서 |
| `groupLayer` | 깊이(들여쓰기 단계) |

예를 들어 위 화면의 앞부분은 이렇게 저장됩니다(`originNo`는 모두 같음).

| 항목 | groupOrd | groupLayer |
|---|---|---|
| 2018 | 0 | 0 |
| NSCA블록 주기화(1월~3월) | 1 | 1 |
| 01/01 | 2 | 2 |
| squat 120x5/3 | 3 | 3 |

`ORDER BY originNo, groupOrd` 한 번이면 트리가 화면에 그릴 순서대로 나오고, `groupLayer`만큼 들여 쓰면 됩니다.

- **하위 항목 추가**: 부모 아래 가지가 끝나는 자리(부모보다 뒤에 있으면서 깊이가 부모 이하인 첫 행)를 찾습니다. 그 뒤 행들의 `groupOrd`를 1씩 밀고, 그 자리에 `groupLayer + 1`로 넣습니다.
- **삭제**: 같은 방법으로 가지가 끝나는 자리를 찾아, 자기 자신과 그 사이의 하위 항목을 모두 지웁니다.
- **접기·펼치기**: 행마다 접힘 상태(`collapse`)와 표시 여부(`flag`)를 저장해서, 다시 들어와도 접어 둔 모양이 유지됩니다.

SQL은 `src/main/java/TrainMapper.xml`(`formula1`~`3`, `deleteFormula*`)에 있습니다.

## 운동 모임

- 모임 글을 올리고 제목, 내용, 장소, 작성자로 검색합니다.
- 정원 안에서 참가 신청과 취소를 할 수 있고, 정원이 차면 신청을 받지 않습니다.
- 장소 이름을 Google Geocoding으로 좌표로 바꿔 Leaflet 지도에 표시합니다.

![모임 목록](docs/party-list.png)

![모임 상세](docs/party-detail.png)

## 기술

| 부분 | 사용한 것 |
|---|---|
| 백엔드 | Java, Spring MVC, MyBatis |
| DB | Oracle |
| 프론트 | JSP, jQuery, Bootstrap, Leaflet(Mapbox 타일) |
| 외부 API | Google Geocoding |

## 코드 위치

| 파일 | 내용 |
|---|---|
| `src/main/java/trainproj/spring/springtrain/TrainController.java` | 운동일지 추가·삭제·수정·접기 |
| `src/main/java/dao/TrainDAO.java` | 추가·삭제할 자리 계산 순서 |
| `src/main/java/TrainMapper.xml` | 트리 순서 계산 SQL |
| `src/main/java/trainproj/spring/springtrain/PartyController.java` | 모임 글, 검색, 참가·취소 |
| `traintogether.sql` | Oracle 테이블과 시퀀스 |

## 실행하려면

1. Oracle에 `train` 계정을 만들고 `traintogether.sql`을 실행합니다.
2. 접속 정보는 `src/main/webapp/WEB-INF/spring/appServlet/servlet-context.xml`에 있습니다.
3. JSP의 `YOUR_GOOGLE_API_KEY`를 내 Google Geocoding API 키로 바꿉니다.
4. Tomcat에 올려 `/springtrain`으로 접속합니다.
