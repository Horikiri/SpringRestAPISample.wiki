コマンドプロンプトの文字コードをutf-8に設定する
```
chcp 65001
```

GETリクエスト送信
```
curl -v  http://localhost:8080/information/api/fetch/all
```

POSTリクエスト送信
```
curl -v -X POST -H "Content-Type: application/json" -d "{\"userID\":\"h@foxbit.co.jp\",\"firstName\":\"HH\",\"lastName\":\"H\",\"createdAt\":\"2020-09-15 10:21:16\",\"modifiedAt\":\"2020-09-15 10:21:16\",\"validUser\":true}" http://localhost:8080/information/api/create
```