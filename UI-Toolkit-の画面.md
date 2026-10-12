ランタイムの UI Toolkit（UIDocument・UXML・USS）でも、コードを書かずに画面をグラフに繋げられる。
画面の配置は Unity の **UI Builder** で行い、このパッケージは UI Builder の Library に「グラフに繋がるコントロール」を足す。

## コントロール

UI Builder の Library（Project の Custom Controls）にある。画面にドラッグして、インスペクタで属性を決める。

| コントロール | すること | uGUI での同じもの |
|---|---|---|
| `GraphButton` | クリックで Raise / Advance / Save / Load | Graph Event Button |
| `GraphParameterLabel` | パラメータの値を書式（`Score: {0}`）で出す | Graph Parameter Text |
| `GraphNodePanel` | グラフが指定したノードにいる間だけ、中の要素を出す | Graph Node Activator |

共通の属性:
- `graph`: グラフ。入れると、下の欄をグラフから選べる（▾）。空なら実行中のグラフを使う

`GraphButton`:
- `action`（Raise / Advance / Save / Load）、`event-name`、`save-slot`（既定 `slot1`）、`disable-without-save`（Load のとき、再開できないうちは押せない。既定 on）

`GraphParameterLabel`:
- `parameter`（パラメータ名）、`format`（既定 `{0}`）。`text` はゲームが始まる前に出しておく文字

`GraphNodePanel`:
- `node`: ノードの場所。ノードのタイトルを `/` で並べる（`Paused`、`Round/Paused`）。コンテナを指せば、中のどこにいても出る
- 中にラベルやボタンを置く（ポーズ・ゲームオーバーの画面など）
- ノードを改名すると外れるので、▾ で選び直す

動くのはゲームの画面のときだけ。UI Builder の中では、パネルを隠したり文字を書き換えたりしない（そのまま編集できる）。

## Scene ノードから画面を開く

Scene ノードのインスペクタの **Screen** の行:
- **Edit Screen**: そのシーンが使っている UXML を UI Builder で開く（2 つ以上ならメニュー）
- **Create Screen…**: まだ無ければ、シーンの隣に `<シーン名>.uxml` を作り、それを出す UIDocument（`UI`）をシーンに置いて、UI Builder で開く。
  Panel Settings はプロジェクトにあればそれを使い、無ければ作る（1920 × 1080 を基準に拡大縮小、Unity の既定のテーマ）

## UI Toolkit 版の Starter

`Assets > Create > Visual Node Editor > Snake Starter (UI Toolkit)` / `Sliding Puzzle Starter (UI Toolkit)`。
グラフとキーは uGUI 版（[[スネークとパズル]]）と同じで、画面だけを UI Toolkit で作る。

- `Snake Title.uxml` / `Snake Game.uxml` / `Snake.uss` と Panel Settings を作り、シーンには UIDocument（`UI`）を置く
- ゲームのスクリプト（`SnakeGame.cs` など）は、Game のシーンの `UI` に付き、画面の `board` の要素の中に蛇やタイルを描く
- 画面は UI Builder でそのまま直せる（色・大きさは `Snake.uss`）
