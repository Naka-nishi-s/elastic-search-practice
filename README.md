# Elasticsearch お試し手順

PowerShellで、このフォルダから実行する。

## 1. Elasticsearchだけ起動し、データを入れる

```powershell
docker compose up -d --wait
```

```powershell
curl.exe -X POST "http://localhost:9200/access-log/_bulk?refresh=true&pretty" -H "Content-Type: application/x-ndjson" --data-binary "@logs.ndjson"
curl.exe -X POST "http://localhost:9200/_bulk?refresh=true&pretty" -H "Content-Type: application/x-ndjson" --data-binary "@app.jsonl"
```

`"errors" : false` なら成功。1つ目は、実行するたびに同じログが追加される。

## 2. curlで検索する

ステータスが500以上(4件)

```powershell
curl.exe "http://localhost:9200/access-log/_search?q=status:>=500&pretty"
```

メッセージに timeout を含む(1件)

```powershell
curl.exe "http://localhost:9200/app-log/_search?q=message:timeout&pretty"
```

同じ trace_id のログを、2つのインデックスから時刻順に(4件)

```powershell
curl.exe "http://localhost:9200/access-log,app-log/_search?q=trace_id:abc123&sort=@timestamp&pretty"
```

## 3. Kibanaを追加で起動する

```powershell
docker compose --profile kibana up -d
```

1. http://localhost:5601 を開く(起動に1分ほどかかることがある)
2. Discoverでデータビューを作る
   - インデックスパターン: `access-log,app-log`
   - タイムスタンプフィールド: `@timestamp`
3. 期間を 2026-12-29 を含む範囲に変える(初期値の直近15分では何も出ない)
4. 検索欄に `trace_id : "abc123"` と入れると、手順2と同じ4件が出る
