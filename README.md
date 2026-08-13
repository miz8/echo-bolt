# Echo Bolt

地図上に描いた稲妻の経路から、距離に応じて遅れて届く雷鳴をシミュレーションするブラウザアプリです。

## Demo

GitHub Pages を有効化後、次の URL で利用できます。

```text
https://<GitHubユーザー名>.github.io/echo-bolt/
```

## 使い方

1. 「ピンを置く」を選び、地図上をクリックして観測者の位置を設定します。
2. 「稲妻を描く」を選び、地図上をドラッグして稲妻の経路を一筆書きします。
3. 必要に応じて音響パラメータと「音の伝播を波紋で表示する」を調整します。
4. 「再生」を押すと、稲光の後に距離に応じた雷鳴が再生されます。

## 公開方法（GitHub Pages）

1. GitHub に `echo-bolt` という公開リポジトリを作成します。
2. このフォルダの内容を `main` ブランチへ push します。
3. リポジトリの **Settings** → **Pages** を開きます。
4. **Build and deployment** の Source に **Deploy from a branch** を選びます。
5. Branch に `main`、Folder に `/(root)` を選んで保存します。

反映後の URL は `https://<GitHubユーザー名>.github.io/echo-bolt/` です。

## 技術

- HTML / CSS / JavaScript の単一ページアプリ
- Leaflet 1.9.4（`index.html` に内包）
- OpenStreetMap タイル
- Web Audio API / OfflineAudioContext

地図タイルの表示にはインターネット接続が必要です。観測者ピンや稲妻パスはブラウザ内だけで処理され、保存・送信されません。

## Credits and third-party licenses

- 地図データ: [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
- 地図ライブラリ: [Leaflet](https://leafletjs.com/)（BSD 2-Clause License）

Leaflet のライセンス全文は [LICENSES/leaflet.txt](LICENSES/leaflet.txt) を参照してください。

## License

Echo Bolt の自作部分は [MIT License](LICENSE) で提供します。Leaflet には別途 BSD 2-Clause License が適用されます。

## 注意

本アプリの雷鳴は教育・表現目的の近似シミュレーションです。実際の雷鳴の物理的な再現や、落雷の危険予測を行うものではありません。
