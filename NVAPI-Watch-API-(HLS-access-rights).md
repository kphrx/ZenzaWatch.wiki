## Endpoint
`POST /v1/watch/{videoId}/access-rights/hls`

### Host
`https://nvapi.nicovideo.jp/`

## Headers
|key|description|
|---|---|
|Content-Type|`application/json`|,
|X-Frontend-Id|ニコニコ動画ページのフロントエンドID。`6`|
|X-Frontend-Version|ニコニコ動画ページのフロントエンドバージョン。`"0"`|
|X-Request-With|`https://www.nicovideo.jp`|
|X-Access-Right-Key|NV Watch APIの `media.domand.accessRightKey`|


## Query params
|key|description|
|---|---|
|actionTrackId|Watch APIの `client.watchTrackId`|

## Request Body
```json
{
  "outputs": [
    [<video_quelity_id>, <audio_quelity_id>]
  ]
}
```

## Response Body
```json
{
  "meta": {
    "status": 201
  },
  "data": {
    "contentUrl": "<hls_url>",
    "createTime": "<request_datetime>",
    "expireTime": "<request_datetime+1day>"
  }
}

```

## 関連
[【重要】ニコニコ動画／生放送のアップデートとニコニコプレミアム会員料金の改定について｜ニコニコインフォ](https://blog.nicovideo.jp/niconews/204439.html?ref=nicotop_1line_news#update_1)