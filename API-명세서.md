# SNACK
***

## 생성
***

```
POST /api/snack
```

- Request
```
{
"storeName":"호호붕어빵",
"food":"boong",
"locationNum":[35.354354, 29.54324],
"location":"대구 중구 동성로",
"time":["09:00", "21:00"]
}
```

- Response
```
SUCCESS
status 201
json { "result" : true, "allSnacks" : "allSnacks" }
```