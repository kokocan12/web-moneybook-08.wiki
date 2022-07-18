## Glossary of terms
- history, histories<br/>
![image](https://user-images.githubusercontent.com/49009864/179517885-0174c6f4-64ea-4190-a734-f554cb396dbb.png)<br/>
지출 혹은 수입 내역을 의미합니다. <br/>

- category, categories<br/>
![image](https://user-images.githubusercontent.com/49009864/179518171-eca5c101-81e9-4ed3-8447-d398eba167b7.png)<br/>
지출 혹은 수입 내역의 분류를 뜻합니다.



## API

### 1. 현재 년월의 전체 내역 가져오기
#### Request
```sh
curl -X GET "http://BASE_URL/api/histories/YYYYMM"
```
#### Response
```json
{
	"totalCount": 13,
	"income": 1822480,
	"spend": 798180,
	"histories": [
		{
			"date":"2022-07-15",
			"income": 130000,
			"spend": 9500,
			"list": [
			{
			"id":"24",
			"category": "문화/여가",
			"type": "spend",
			"contents": "스트리밍서비스 정기 결제",
			"mean": "현대카드",
			"amount": 10900,
			},
			{
			"id":"25",
			"category": "월급",
			"type": "income",
			"contents": "스트리밍서비스 정기 결제",
			"mean": "현대카드",
			"amount": 1820000,
			}
			]
		}
	]
}
```

### 2. 현재 년월의 카테고리별 지출 금액 가져오기
#### Request
```sh
curl -X GET "http://BASE_URL/api/histories/categories/YYYYMM"
```

#### Response
```json
{
	"totalSpend": 834640,
	"list": [
		{
			"category" : "생활",
			"amount": 536460
		},
		{
			"category" : "의료/건강",
			"amount": 125300
		},
		{
			"category" : "쇼핑/뷰티",
			"amount": 56000
		}
	]
}
```
### 3. 내역 등록
#### Request
```sh
curl -d '{"date": "2022-07-18","category": "문화/여가","contents": "스트리밍서비스 정기 결제","mean": "현금","type": "spend"}' \
-H "Content-Type: application/json" \
-X POST "http://BASE_URL/api/histories"
```
#### Response
```json
{
        "id": "24",
	"date": "2022-07-18",
	"category": "문화/여가",
	"contents": "스트리밍서비스 정기 결제",
	"mean": "현금",
	"type": "spend"
}
```

### 4. 내역 수정
#### Request
```sh
curl -d '{"date": "2022-07-18","category": "문화/여가","contents": "스트리밍서비스 정기 결제","mean": "현금","type": "spend"}' \
-H "Content-Type: application/json" \
-X PUT "http://BASE_URL/api/histories/:id"
```
#### Response
```json
{
        "id": "24",
	"date": "2022-07-18",
	"category": "문화/여가",
	"contents": "스트리밍서비스 정기 결제",
	"mean": "현금",
	"type": "spend"
}
```

### 5. 내역 삭제
#### Request
```sh
curl -X DELETE "http://BASE_URL/api/histories/:id"
```
#### Response
```json
{
        "id": "24"
}
```