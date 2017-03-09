### http url 호출하기
curl --data "message=Test" http://10.40.80.129:6060/send/01020276648 -> POST로 호출됨

### curl post 호출하기
curl -X POST http://59.11.108.124:6180/vcc/v1/optimum -d "{}" -H "Content-Type: application/json"