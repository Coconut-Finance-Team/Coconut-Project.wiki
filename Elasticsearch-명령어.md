### **인덱스 삭제** 
기존 인덱스를 삭제합니다:
curl -X DELETE "http://localhost:9200/stocks"

### **새 인덱스 생성** 
수정된 `settings.json`을 사용해 새 인덱스를 생성합니다:
curl -X PUT 'http://localhost:9200/stocks' \
-H 'Content-Type: application/json' \
-d @settings.json


### **검색 테스트** 
"SK하이닉스"가 검색되는지 확인합니다:
curl -X GET 'http://localhost:9200/stocks/_search' \
-H 'Content-Type: application/json' \
-d '{
  "query": {
    "match": {
      "stockName": "SK하이닉스"
    }
  }
}'

### **Elasticsearch 클러스터 상태**
`curl -X GET "http://localhost:9200/_cluster/health?pretty"`

### **Elasticsearch에 설정된 인덱스와 데이터**
`curl -X GET "http://localhost:9200/stocks/_mapping?pretty"`, 
`curl -X GET "http://localhost:9200/stocks/_settings?pretty"