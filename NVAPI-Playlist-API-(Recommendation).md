## Decoded playlist parameter
```json
{"type":"recipe","context":{"recipeId":"video_watch_video_recommendation_recommend","recipeVersion":0,"recipeParameters":[]}}
```

## Endpoint
`GET /v1/playlist/recipe-id`

### Host
`https://nvapi.nicovideo.jp/`

## Headers
|key|description|
|---|---|
|X-Frontend-Id|`_frontendId`パラメーターと同じ。ヘッダーかパラメーターか片方にあれば通る|
|X-Frontend-Version|`_frontendVersion`パラメーターと同じ。無くても通る|

## Query params
|key|description|
|---|---|
|videoId|動画ID|
|recipeId|`context.recipeId`|
|recipeVersion|`context.recipeVersion`|
|site|公式プレイヤーでは`"niconico"`がハードコードされてる|

### ソースコード上であるけど使われてないやつ
|key|description|
|---|---|
|page|ページネーションされた番号|
|pageSize|1ページあたりの最大量|
|_frontendId|`X-Frontend-Id`ヘッダーと同じ。ヘッダーかパラメーターか片方にあれば通る|
|_frontendVersion|`X-Frontend-Version`ヘッダーと同じ。無くても通る|
|_language|多分返してくる言語の設定|

## 参照
- [［おすすめの動画］が再生リストに対応に、関連動画を連続再生する際次に再生する動画の情報が表示されるように【PC版ニコニコ動画】｜ニコニコインフォ](https://blog.nicovideo.jp/niconews/164735.html)