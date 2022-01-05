# Account

## CREATE

계정 추가

> URL
> 

```java
POST /account
```

> Request Body
> 

```json
{
    "id": "test1",
    "pw": "pw",
    "service": 1,
    "stage": 0,
    "des": "asdf"
}
```

> Response
> 

```json
{
	"status": 200,
	"message": "Success"
}
```

## READ

페이지 조회

> URL
> 

```java
GET /account
```

> Parameter
> 

| page | int(default = 0) |  |
| --- | --- | --- |
| range | int(default = 15) |  |
| stage (optional) | int (dv = 0, st = 1, pr = 2)  |  |
| service (optional) | int (0 = JOBDA, 1 = CMS) |  |

> Response
> 

```json
{
	"status": 200,
	"message": "Success",
	"data": [
		{
			"idx": 1,
			"id": "adfkoa",
			"pw": "asdd",
			"stage": 0,
			"service": 1, (0 = JOBDA, 1 = CMS)
			"des": "dfjiawefj"
		}
	]
}
```

상세 조회

> URL
> 

```java
GET /account/{idx}
```

> Response
> 

```json
{
	"status": 200,
	"message": "Success",
	"data": {
		"idx": 1,
		"id": "adfkoa",
		"pw": "asdd",
		"stage": 0,
		"service": 1, (0 = JOBDA, 1 = CMS)
		"des": "dfjiawefj"
	}
}
```

## UPDATE

계정 수정

> URL
> 

```java
PUT /account/{idx}
```

> Request Body
> 

```json
{
    "id": "test1",
    "pw": "pw",
    "service": 1,
    "stage": 0,
    "des": "asdf"
}
```

> Response
> 

```json
{
	"status": 200,
	"message": "Success"
}
```

## DELETE

계정 삭제

> URL
> 

```java
DELETE /account/{idx}
```

> Response
> 

```json
{
	"status": 200,
	"message": "Success"
}
```