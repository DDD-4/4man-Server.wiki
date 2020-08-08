미정된부분은 italic

### Member
- 아이디(식별용) id _varchar(50)_ PRIMARY KEY
- 주요 지역 main_area _varchar(20)_
- 선호 메뉴 menu_preference varchar(20)
- 자기 소개 self_intro varchar(1000)
- 나이 age int
- 직업 job varchar(20)


```SQL
CREATE TABLE member (
  id varchar(50) PRIMARY KEY,
  main_area varchar(20),
  self_intro varchar(1000),
  age int,
  job varchar(20)
);
```