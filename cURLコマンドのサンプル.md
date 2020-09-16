コマンドプロンプトの文字コードをutf-8に設定する
```
chcp 65001
```

GETリクエスト送信
```
curl -v  http://localhost:8080/information/fetch/all
curl -v  http://localhost:8080/information/fetch/a@foxbit.co.jp
```

POSTリクエスト送信
```
curl -v -X POST -H "Content-Type: application/json" -d "{\"userID\":\"h@foxbit.co.jp\",\"firstName\":\"HH\",\"lastName\":\"H\",\"createdAt\":\"2020-09-15 10:21:16\",\"modifiedAt\":\"2020-09-15 10:21:16\",\"validUser\":true}" http://localhost:8080/information/api/create
```

PUTリクエスト送信
```
curl -X PUT http://localhost:8080/information/update/c@foxbit.co.jp/CC/C
```

DELETEリクエスト送信
```
curl -X DELETE http://localhost:8080/information/delete/c@foxbit.co.jp
```