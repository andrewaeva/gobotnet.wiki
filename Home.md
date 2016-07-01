Документация

#Api


* /api/v1/register/:name/:information

> Когда бот приходит в первый раз он регистрируется


Parameters 
* name - уникальное имя зараженной машины
* information - данные о машине в кодировке Base64 (вывод команд whoami, ipconfig)


***

#Database

```
drop table if exists users;
create table users(
    uuid varchar(32) primary key ,
    ip text ,
    name text,
    command text,
    status boolean,
    time datetime,
    information text
);

drop table if exists output;
create table output(
    command_uuid varchar(32) primary key,
    uuid varchar(32),
    output text
);

drop table if exists screenshots;
create table screenshots(
    screen_uuid varchar(32) primary key,
    uuid varchar(32),
    screen text
);

drop table if exists download;
create table download(
    download_uuid varchar(32) primary key,
    uuid varchar(32),
    download_base64_data text
);

drop table if exists upload;
create table upload(
    upload_base64_data text,
    uuid varchar (32),
    foreign key(uuid) references users(uuid)
);
```
#Frontend
Способы закрепления