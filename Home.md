Welcome to the aatrade wiki!

##### 仕様的なの
- 買取と販売の2種類がある
- キャラ名・アイテム名・個数・単価を入力して登録
- 買いたい/売りたい場合は、キャラ名と個数を入力する
- 販売/買取終わったら、終了ボタン押してクローズする

##### DB
```
create table merchandise (
    mid integer primary key autoincrement,
    type varchar(10) not null,
    character varchar(200) not null,
    item varchar(500) not null,
    num integer not null,
    cost integer not null,
    comment text,
    created CURRENT_TIMESTAMP
);
create table bid (
    bid integer primary key autoincrement,
    mid integer not null,
    character varchar(200) not null,
    num integer not null,
    comment text,
    created CURRENT_TIMESTAMP
);
```