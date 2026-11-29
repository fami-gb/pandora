<h1 align="center"><img src="docs/banner.svg" alt="Pandora" width="100%"></h1>

<div align="center">

その箱には、煩雑な男のロマンが封じられている。  
いかなる端末からでも動画を納め、呼び覚ますことができる。

</div>

<p align="center">⟡ ─── ✦ ─── ⟡</p>

- **千里眼**：サムネイルをなぞればシーンが浮かび上がり、どれがどれかもう迷わない
- **采配**：複数を選び、D&D でフォルダへ移すもゴミ箱へ送るも意のまま
- **流転**：縦スクロールのフィードで 1 本ずつ流し見できる（TikTok 風）
- **不屈**：アップロードは tus。電波が途絶えても続きから再開する
- **変容**：HEVC / VP9 / mkv などは H.264 MP4 へ自ら姿を変え、iPhone でも Android でも PC でも再生できる
- **使者**：PWA として迎え入れれば、Android の共有メニューから直接送れる

> [!tip]
> - スマホは長押しで選択の儀が始まる。あとはタップで加えよ  
> - PC は Ctrl+クリック、Shift で範囲、空白からドラッグしても範囲を選べる  
> - プレーヤーは ←/→ で前後の動画、Space、J/L で ±10 秒、F で全画面、M でミュート。スマホは左右スワイプ  

<p align="center">⟡ ─── ✦ ─── ⟡</p>

## Ⅰ 開封の儀

```sh
cp .env.example .env   # DATA_DIR / LIBRARY_DIR を確認
docker compose up -d --build
docker compose exec pandora vv import   # LIBRARY_DIR の動画を「未分類」に登録(冪等👌)
```

http://localhost:8080 にて箱は開かれる。

### 動画の奉納

動画を納めた後は、サムネイルとプレビューの生成（必要なら変換も）が人知れず進む。1000 本あれば数十分を要するので、気長に待たれよ。CPU に余力あらば `.env` の `WORKERS=2` を勧める。

`LIBRARY_DIR` に後から動画を直接置いたなら、画面左下の「ライブラリを再スキャン」を押すか `vv import` を唱えよ。サムネイルや変換ファイルが欠けた時は `vv verify` で再び形を与えられる。

### 動画の葬送

> [!caution]
> - ゴミ箱の動画は 30 日（`TRASH_DAYS`）を経て完全に削除される。完全削除すると **元ファイルもディスクから消える**。
> - フォルダを消しても中の動画は滅びず、1 つ上の階層へ移るのみ

<p align="center">⟡ ─── ✦ ─── ⟡</p>

## Ⅱ 箱の遷座

箱の記憶は `DATA_DIR` と `LIBRARY_DIR` の 2 か所にのみ宿る。  
移した後は `.env` で 2 つのパスを書き換え、`vv import` → `vv verify` を唱えれば元どおりになる。  
ファイルを移動・改名していても、`import` が中身を見極めて付け替える。

<p align="center">⟡ ─── ✦ ─── ⟡</p>

## Ⅲ 鍛冶場

```sh
# サーバー（Go 1.26、ffmpeg が PATH に必要）
cd server && DATA_DIR=../data LIBRARY_DIR=../../videos go run .
# フロント（Vite が /api と /media を :8080 へプロキシ）
cd web && npm install && npm run dev
# テスト
cd server && go test ./...
```
