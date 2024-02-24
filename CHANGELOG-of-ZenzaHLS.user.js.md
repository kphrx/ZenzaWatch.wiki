[Install link](../raw/playlist-deploy/dist/ZenzaHLS.user.js)

- [`lit-html`のアップデート](/segabito/ZenzaWatch/compare/master...kphrx:fix-videoinfo-render-error)
- [`lit`をUNPKGからではなくjsDelivr(esm.run)から読み込むように変更](/kphrx/ZenzaWatch/compare/fix-videoinfo-render-error...chore/migrate-unpkg-to-jsdelivr)
  - 「`lit-html`のアップデート」に依存
- Cookiesを付けてマニフェストを取得する
  - 「[新動画サーバー(Domand)への対応](/kphrx/ZenzaWatch/compare/watch-api-data...feat/new-media-server-domand)」に含まれる
  - 未使用のFetchLoaderを削除
- [ニコニコガレージのZenzaWatchで機能させる](/segabito/ZenzaWatch/compare/master...kphrx:fix/niconico-garage-url)
  - ZenzaWatchのプレイヤーが開く想定のURLで欠けていた条件を追加