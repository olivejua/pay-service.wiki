```sql
create database paydb default character set utf8mb4 collate utf8mb4_unicode_ci;
```

```sql
CREATE TABLE users (
	id int unsigned AUTO_INCREMENT PRIMARY KEY,
	name varchar(30) not null,
	email varchar(50) not null,
	status varchar(20) not null, -- active, withdrawn
	current_balance decimal(15, 2) not null,
	accountBank varchar(20) not null,
	accountNumber varchar(50) not null,
	created_at timestamp default current_timestamp,
	updated_at timestamp default current_timestamp on update current_timestamp
);
```

- 결제수단은 계좌이체이며, 예금주는 유저명과 동일하다. 


```sql
CREATE TABLE user_limits (
	id int unsigned auto_increment primary key,
	user_id int unsigned not null,
	max_balance decimal(15, 2) not null, -- 최대 보유한도
	single_payment_limit decimal(15, 2) not null, -- 1회 결제 한도 금액
	daily_payment_limit decimal(15, 2) not null, -- 1일 결제 한도 금액
	monthly_payment_limit decimal(15, 2) not null, -- 1달 결제 한도 금액
	created_at timestamp default current_timestamp,
	updated_at timestamp default current_timestamp on update current_timestamp
);

create index user_id on user_limits;
```


```sql
CREATE TABLE payments (
	id int unsigned AUTO_INCREMENT PRIMARY KEY,
	user_id int unsigned not null,
	amount decimal(15, 2) not null,
	status varchar(20) not null, -- done, canceled
	transaction_id varchar(100) not null unique, -- 결제 대행사 id
	created_at timestamp default current_timestamp,
	updated_at timestamp default current_timestamp ON UPDATE CURRENT_TIMESTAMP, -- 결제 정보 업데이트 시각
	canceled_at timestamp null,
);

create index user_id on payments;
```

```sql
CREATE TABLE paybacks (
	id int unsigned AUTO_INCREMENT PRIMARY KEY,
	payment_id int unsigned not null,
	amount decimal(15, 2) not null,
	status varchar(20) not null, -- done, canceled
	created_at timestamp default current_timestamp,
	updated_at timestamp default current_timestamp ON UPDATE CURRENT_TIMESTAMP, -- 결제 정보 업데이트 시각
	canceled_at timestamp null,
);

create index payment_id on paybacks;
```



