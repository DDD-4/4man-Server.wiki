미정된부분은 italic

### Member
- 아이디(식별용) id _varchar(50)_ PRIMARY KEY
- 주요 지역 main_area _varchar(20)_
- 선호 메뉴 menu_preference varchar(20)
- 자기 소개 self_intro varchar(1000)
- 나이 age int
- 직업 job varchar(20)


```SQL
create table member
(
	id varchar(50) not null
		primary key,
	main_area varchar(20) null,
	self_intro varchar(1000) null,
	age int null,
	gender varchar(20) null
);
```

### Meeting
- 아이디(식별용) id int AUTO_INCREMENT PRIMARY KEY
- _좌표 coordinates varchar(100)_
- _시간대 due varchar(100)_
- _가격대 price_range varchar(100)_
- _음식 menu varchar(100)_
- 인원 number_of_people int 


```SQL
CREATE TABLE meeting (
  id int AUTO_INCREMENT PRIMARY KEY,
  coordinates varchar(100),
  due varchar(100),
  price_range varchar(100),
  menu varchar(100),
  number_of_people int 
);
```