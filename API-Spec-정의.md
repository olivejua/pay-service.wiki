

## 결제 

### Request
```HTTP
POST /pay/payments HTTP/1.1 
Host: localhost:8080 
Content-Type: application/json 
Accept: application/json 
Request-Time: <timestamp> // 요청시각 (5초 제한을 체크하기 위해 사용)
Content-Length: <calculated-length>

{ 
	"userId": 12345,
	"amount": 50000
}
```
### Response
#### 1) 201 created
```http
HTTP/1.1 201 CREATED 
Content-Type: application/json 

{ 
	"id": "1",
	"userId": 12345,
	"amount": 50000,
	"accountBank": "NH",
	"accountNumber": "123-12-123456-12",
	"status": "PENDING", 
	"createdAt": "2024-08-31 12:00:00"
}
```

#### 2) 400 Bad Request : 유저가 존재하지 않거나 탈퇴 상태인 경우
```json
{ 
	"code": "USER_NOT_FOUND_OR_WITHDRAWN",
	"message": "User does not exist or is in a withdrawn state."
}
```

#### 3) 400 Bad Request : 결제 요청정보가 존재하지 않는 경우
```json
{ 
	"code": "MISSING_PAYMENT_INFO", 
	"messasge": "Payment request information is missing." 
}
```

#### 4) 400 Bad Request : 최대보유한도를 초과한경우
```json
{ 
	"code": "MAX_BALANCE_EXCEEDED",
	"message": "Payment amount exceeds the user's maximum allowed balance."
}
```

#### 5) 400 Bad Request : 1개월 결제한도를 초과한 경우
```json
{ 
	"code": "MONTHLY_LIMIT_EXCEEDED",
	"message": "Monthly payment limit exceeded."
}
```

#### 6) 400 Bad Request : 1일 결제한도를 초과한 경우
```json
{ 
	"code": "DAILY_LIMIT_EXCEEDED", 
	"message": "Daily payment limit exceeded." 
}
```

#### 7) 400 Bad Request : 1일 결제한도를 초과한 경우
```json
{ 
	"code": "SINGLE_PAYMENT_LIMIT_EXCEEDED", 
	"message": "Single payment limit exceeded." 
}
```

#### 8) 400 Bad Request : 결제 대행사에서 실패응답이 온 경우 (한도초과/잔액부족/은행점검시간 등등)
-> 이거 하나하나 다 고려해야하나?
```json
{ 

	"code": "SINGLE_PAYMENT_LIMIT_EXCEEDED", 
	"message": "Single payment limit exceeded." 
}
```


#### 10) 503 Service Unavailable : 처리시간 한도 초과 (타임아웃)
```http
HTTP/1.1 408 Request Timeout 
Content-Type: application/json 
Content-Length: <calculated-length> 

{ 
	"code": "PAYMENT_TIMEOUT", 
	"message": "Payment processing time exceeded the limit of 5 seconds." 
}
```


---

## 결제 취소
(DELETE는 데이터삭제인데 결제 취소가 데이터삭제는 아니잖아...)
### Request
```HTTP
POST /pay/payments/{paymentId}/cancel HTTP/1.1 
Host: localhost:8080 
Content-Type: application/json 
Accept: application/json 
Request-Time: <timestamp> // 요청시각 (5초 제한을 체크하기 위해 사용)
Content-Length: <calculated-length>

{
	"userId": 12345
}
```
### Response
#### 1) 200 OK 
```http
HTTP/1.1 200 OK 
Content-Type: application/json 

{ 
	"id": "1",
	"amount": 50000,
	"accountBank": "NH",
	"accountNumber": "123-12-123456-12",
	"transactionId": 12345,
	"approvedAt": "2024-08-31 12:00:00",
	"status": "CANCEL_PENDING", 
	"createdAt": "2024-08-31 12:00:00", 
	"updatedAt": "2024-08-31 19:00:00"
}
```
#### 2) 403 Forbidden: 유저가 존재하지 않거나 탈퇴 상태인 경우

```json
{ 
	"code": "USER_NOT_FOUND_OR_WITHDRAWN", 
	"message": "User does not exist or is in a withdrawn state." 
}
```
#### 3) 404 Not Found: 결제 정보가 존재하지 않는 경우
```json
{ 
	"code": "PAYMENT_NOT_FOUND", 
	"message": "Payment information not found." 
}
```

#### 4) 403 Forbidden: 결제 정보의 결제자가 요청 유저가 아닌 경우 
```json
{ 
	"code": "UNAUTHORIZED_CANCELLATION", 
	"message": "The requester is not authorized to cancel this payment." 
}
```
#### 5) 400 Bad Request: 결제 건이 이미 취소 상태인 경우
```json
{ 
	"code": "ALREADY_CANCELED", 
	"message": "The payment has already been canceled." 
}
```


## 페이백
### Request
```HTTP
POST /pay/paybacks HTTP/1.1 
Host: localhost:8080 
Content-Type: application/json 
Accept: application/json 
Authorization: ${인증정보} //필요한 경우
Request-Time: <timestamp> // 요청시각 (5초 제한을 체크하기 위해 사용)
Content-Length: <calculated-length>

{ 
	"userId": 1,
	"paymentId": 1
}
```
### Response

#### 1) 201 Created
```http
HTTP/1.1 201 CREATED 
Content-Type: application/json 
Content-Length: <calculated-length> 

{ 
	"paymentId": 1, 
	"amount": 5000, 
	"status": "COMPLETED", 
	"createdAt": "2024-08-31 12:00:00"
}
```

#### 2) 403 Forbidden: 유저가 존재하지 않거나 탈퇴 상태인 경우
```json
{ 
	"code": "USER_NOT_FOUND_OR_WITHDRAWN", 
	"message": "User does not exist or is in a withdrawn state." 
}
```

#### 3) 404 Not Found: 결제 정보가 존재하지 않는 경우
```json
{ 
	"code": "PAYMENT_NOT_FOUND", 
	"message": "Payment information not found." 
}
```

#### 4) 400 Bad Request: 결제건의 페이백이 이미 존재하는 경우
```json
{ 
	"code": "PAYBACK_ALREADY_EXISTS", 
	"message": "Payback for this payment already exists." 
}
```

#### 5) 204 No Content: 현재 적용 가능한 페이백 정책이 존재하지 않는 경우
```json

```

#### 6) 408 Request Timeout: 처리 시간 5초 초과 (타임아웃)
```json
{ 
	"code": "PAYBACK_TIMEOUT", 
	"message": "Payback processing time exceeded the limit of 5 seconds." 
}
```

## 페이백 취소

### Request
```http
POST /pay/paybacks/cancel HTTP/1.1 
Host: example.com 
Content-Type: application/json 
Accept: application/json 

{ 
	"userId": 12345, 
	"paymentId": 1, 
}
```


### Response
#### 1) 200 OK
```http
HTTP/1.1 200 OK 
Content-Type: application/json 
Content-Length: <calculated-length> 

{ 
	"id": 1,
	"paymentId": 1, 
	"amount": 300,
	"status": "COMPLETED",
	"createdAt": "2024-08-31 12:00:00",
	"updatedAt": "2024-08-31 19:00:00",
	"canceledAt": "2024-08-31 19:00:00"
}
```

#### 2) 403 Forbidden: 유저가 존재하지 않거나 탈퇴 상태인 경우
```json
{ 
	"code": "USER_NOT_FOUND_OR_WITHDRAWN", 
	"message": "User does not exist or is in a withdrawn state." 
}
```
#### 3) 204 No Content: 결제 취소건의 페이백이 존재하지 않는 경우
```json
```
#### 4) 400 Bad Request: 결제 취소건의 페이백이 이미 취소 상태인 경우
```json
{ 
	"code": "ALREADY_CANCELED", 
	"message": "The payback has already been canceled." 
}
```
#### 5) 408 Request Timeout: 처리 시간 5초 초과 (타임아웃) 
```json
{ 
	"code": "PAYBACK_CANCELLATION_TIMEOUT", 
	"message": "Payback cancellation processing time exceeded the limit of 5 seconds." 
}
```












