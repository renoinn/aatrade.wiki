Welcome to the aatrade wiki!

##### 仕様的なの
- 買取と販売の2種類がある
- キャラ名・アイテム名・個数・単価を入力して登録
- 買いたい/売りたい場合は、キャラ名と個数を入力する
- 販売/買取終わったら、終了ボタン押してクローズする
- 削除には削除コードを使う

##### DB
```
create table merchandise (     
    mid integer primary key autoincrement,
    type text not null,        
    character text not null,   
    item text not null,        
    num integer not null,      
    cost integer not null,
    closed integer not null default 0,
    deleted integer default 0,
    delete_code integer not null,   
    comment text,
    created default CURRENT_TIMESTAMP
    updated text,
);
create table bid (
    bid integer primary key autoincrement,
    mid integer not null,
    character text not null,
    num integer not null,
    deleted integer default 0,
    delete_code integer not null,   
    comment text,
    created default CURRENT_TIMESTAMP
    updated text,
);

create table merchandise(mid, type, closed, deleted, created);
create table bid(mid, bid, deleted, created);
```