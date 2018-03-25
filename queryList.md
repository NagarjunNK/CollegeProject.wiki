create database alumini_mgnt;

use alumini_mgnt;

create table Announcement(id BIGINT(19) AUTO_INCREMENT,message VARCHAR(500),PRIMARY KEY (id));

create table Events(eventid BIGINT(19) AUTO_INCREMENT,title VARCHAR(100),description VARCHAR(500), place VARCHAR(100),time LONG,PRIMARY KEY (eventid));

create table Alumni(id BIGINT(19) AUTO_INCREMENT,name VARCHAR(100),dob LONG,batchyear LONG,passoutyear LONG, degree VARCHAR(100),currentposition VARCHAR(500), email VARCHAR(100),mobilenumber LONG,PRIMARY KEY (id));

create table User(id BIGINT(19) AUTO_INCREMENT,name VARCHAR(100), password VARCHAR(500), role VARCHAR(100),PRIMARY KEY(id));

 create table Conversation(id BIGINT(19) AUTO_INCREMENT, user1id BIGINT(19), user2id BIGINT(19),message VARCHAR(5000),time LONG,isread BOOLEAN not null default 0,PRIMARY KEY(id),FOREIGN KEY (user1id) REFERENCES User(id),FOREIGN KEY (user2id) REFERENCES User(id));

create table thoughts(id BIGINT(19) AUTO_INCREMENT,message VARCHAR(1500),name VARCHAR(500),PRIMARY KEY (id));

insert into User values(default,'admin','admin','admin');

create table ContactUs(id BIGINT(19) AUTO_INCREMENT,message VARCHAR(1500),name VARCHAR(500),email VARCHAR(500),PRIMARY KEY (id));