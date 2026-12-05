# lp-starter demo

LP スターターテンプレートの見本サイト（ビルド済みの静的ファイルだけ）。

- サイト: https://banquetkuma.github.io/lp-starter-demo/
- 中身は架空の予約サービス「Slotly」と架空の会社「Example Inc.」の見本です。実在の製品・会社ではありません。事例の店名・数値もすべて架空です。
- ソースはこのリポジトリにはありません。

更新するときは、テンプレート側で次を実行し、`out/external` の中身をこのリポジトリに入れ替えて push します。

```powershell
$env:BASE_PATH='/lp-starter-demo/'; $env:SITE_URL='https://banquetkuma.github.io/lp-starter-demo'
npm run build
npm run publish:build
```
