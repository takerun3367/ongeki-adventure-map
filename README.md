# オンゲキアドベンチャー マップ（GitHub Pages）

公開URL: https://takerun3367.github.io/ongeki-adventure-map/
このURLは広く一般に公開する前提。常に最新のマップへつながるよう構成している。

## 構成

- `/` （index.html）: 最新のマップへの転送ページ。共有はこのURLで行う。
- `/maps/`: マップ一覧（新しい順）。各マップページ上部の「マップ一覧」リンクからも来られる。
- `/school-trip/`: 修学旅行編マップ本体。解放状況はこのマップ専用の localStorage キー（ongeki-adventure-demo-unlocked-v1 など、従来キー）で保存される。

## 新しいマップが追加されたときの手順

1. 新マップのページを `/<map-id>/index.html` として追加する。localStorage キーはマップごとに別にする（例: ongeki-adventure-<map-id>-unlocked-v1）。
2. 新マップのページ上部に「マップ一覧」（`../maps/` へのリンク）のナビを付ける。
3. ルートの `index.html` の転送先を新マップのパスに書き換える。
4. `/maps/index.html` の一覧の先頭に新マップを追加し、「最新のマップ」バッジを新マップへ付け替える。
5. コミットして push する（Pages への反映に1分ほどかかる）。

過去のマップは一覧から辿れる場所に残るが、通常は見られない前提でよい。
