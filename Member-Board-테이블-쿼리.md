create table members(
num int not null,
email varchar2(50) not null primary key,
name varchar2(30) not null,
passwd varchar2(30) not null,
regdate date not null
);

-- members 시퀀스
create sequence member_seq
start with 0
increment by 1
minvalue 0
nomaxvalue;

commit;