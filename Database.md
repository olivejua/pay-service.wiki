```sql
create database paydb default character set utf8mb4 collate utf8mb4_unicode_ci;
```

```sql
CREATE TABLE users (
	id bigint AUTO_INCREMENT PRIMARY KEY,
	name varchar(30) not null,
	email varchar(50) not null,
	status varchar(20) not null, -- active, withdrawn
	current_balance decimal(15, 2) not null, -- 현재보유잔액
	account_bank varchar(20) not null,
	account_number varchar(50) not null,
	created_at timestamp default current_timestamp,
	updated_at timestamp default current_timestamp on update current_timestamp
);

```

- 결제수단은 계좌이체이며, 예금주는 유저명과 동일하다. 


```sql
CREATE TABLE user_limits (
	id bigint auto_increment primary key,
	user_id bigint not null unique,
	max_balance bigint not null, -- 최대 보유한도
	single_payment_limit bigint not null, -- 1회 결제 한도 금액
	daily_payment_limit bigint not null, -- 1일 결제 한도 금액
	monthly_payment_limit bigint not null, -- 1달 결제 한도 금액
	created_at timestamp default current_timestamp,
	updated_at timestamp default current_timestamp on update current_timestamp
);
```


```sql
CREATE TABLE payments (
	id bigint AUTO_INCREMENT PRIMARY KEY,
	user_id bigint not null,
	amount bigint not null,
	status varchar(20) not null, -- done, canceled
	transaction_id varchar(100) unique, -- 결제 대행사 id
	created_at timestamp default current_timestamp,
	updated_at timestamp default current_timestamp ON UPDATE CURRENT_TIMESTAMP, -- 결제 정보 업데이트 시각
	approved_at timestamp null,
	canceled_at timestamp null
);

create index user_id on payments(user_id);
create index status on payments(status);
```

```sql
CREATE TABLE paybacks (
	id bigint AUTO_INCREMENT PRIMARY KEY,
	policy_id bigint not null,
	payment_id bigint not null,
	amount bigint not null,
	status varchar(20) not null, -- done, canceled
	created_at timestamp default current_timestamp,
	updated_at timestamp default current_timestamp ON UPDATE CURRENT_TIMESTAMP, -- 결제 정보 업데이트 시각
	canceled_at timestamp null
);

create index payment_id on paybacks(payment_id);
create index status on paybacks(status);
```


```sql
CREATE TABLE payback_policies ( 
	id bigint AUTO_INCREMENT PRIMARY KEY, -- 페이백 정책 고유 ID 
	name VARCHAR(255) NOT NULL, -- 정책 이름 (예: "2024년 봄 이벤트") 
	start_date DATETIME NOT NULL, -- 정책 시작일 
    end_date DATETIME NOT NULL, -- 정책 종료일 
    is_active tinyint(1) not null, -- 활성여부
	rate DECIMAL(5, 2) NOT NULL, -- 페이백 비율 (예: 5.00 -> 5%) 
	max_payback_amount bigint DEFAULT NULL, -- 최대 페이백 금액 (선택 사항) 
	min_payment_amount bigint DEFAULT NULL, -- 정책이 적용되는 최소 결제 금액 (선택 사항) 
	created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- 정책 생성 시각 
	updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP -- 정책 업데이트 시각 
);
```
