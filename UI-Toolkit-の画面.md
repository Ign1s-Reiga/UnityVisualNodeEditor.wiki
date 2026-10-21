ランタイムの UI Toolkit（UIDocument・UXML・USS）でも、コードを書かずに画面をグラフに繋げられる。画面はグラフのノードに付け、ノードが替わると画面も替わる。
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
- 書式は訳せない。翻訳するゲームでは、Label の text に Localized String のバインディングを足し、その中に値を入れる（[[翻訳と Unity Localization]]）

`GraphNodePanel`:
- `node`: ノードの場所。ノードのタイトルを `/` で並べる（`Paused`、`Round/Paused`）。コンテナを指せば、中のどこにいても出る
- 中にラベルやボタンを置く（ポーズ・ゲームオーバーの画面など）
- ノードを改名すると外れるので、▾ で選び直す

動くのはゲームの画面のときだけ。UI Builder の中では、パネルを隠したり文字を書き換えたりしない（そのまま編集できる）。

## 画面はノードに付ける

タイトル画面・設定画面・ポーズ画面・HUD は、Unity のシーンではない。シーンは重い中身（レベル・3D の世界）の単位で、画面はグラフのノードに付ける。
タイトル・設定のように画面だけが替わるところは State ノードにすればよく、シーンを分けなくてよい（画面の切り替えにシーンの読み込みは要らない）。

State・Scene・Container ノードのインスペクタの **Screen**:
- UXML を入れると、グラフがそのノードにいる間（コンテナなら中のどこかにいる間）その画面が出る
- 空なら **Create Screen…**: グラフの隣に `<グラフ名> <ノード名>.uxml`（見出しだけ）を作って入れ、UI Builder で開く（入れたことは Undo できる）
- 入っていれば **Edit Screen**: UI Builder で開く

画面を出すのは **Graph Screen Host**（`Add Component > Visual Node Editor > Graph Screen Host`）。Graph Runner と同じ GameObject に、UIDocument と一緒に付ける。
- 今の場所に沿って重ねる: 入っているコンテナの画面を外側から、いちばん上に今のノードの画面（例: コンテナ `Round` の HUD の上に、`Paused` のポーズ画面）
- 画面は一度だけ作って覚えておき、戻ってきたら同じものを出す（HUD の文字や盤の中身が残る）
- 画面の枠はクリックを受けない。中の要素だけがクリックを受けるので、上の画面の空いた所から下の画面のボタンを押せる。下をふさぎたい画面（ポーズなど）は、画面いっぱいの要素を中に置く
- ツールバーの **Play** で Graph Runner を置くとき、ノードに画面があれば UIDocument と Graph Screen Host も付く（Panel Settings はプロジェクトにあればそれ、無ければグラフの隣に作る）。
  前からある Graph Runner に付いていなければ、付けるか尋ねる

`GraphNodePanel` は、1 つの画面の中で一部だけを出し分けるときに使う（画面ごと替えるならノードの画面）。
0.16 の Scene ノードの Create Screen… で作った画面は、シーンの `UI`（UIDocument）に残って出る。ノードに移すには、その UXML をノードの **Screen** に入れ、シーンの `UI` を消す（残すと、Graph Screen Host の画面と 2 枚重なる）。

## UI Toolkit 版の Starter

`Assets > Create > Visual Node Editor > Snake Starter (UI Toolkit)` / `Sliding Puzzle Starter (UI Toolkit)`。
遊びとキーは uGUI 版（[[スネークとパズル]]）と同じで、シーンは 1 つ（`Snake.unity`）。画面はノードに付いている:

| ノード | 画面 |
|---|---|
| `Title`（State） | タイトル（Start のボタン。Enter でも始まる） |
| `Round` / `Levels`（コンテナ） | Game: スコアと盤（`board`）。中にいる間ずっと出る |
| `Ready`・`Paused`・`Solved` | Game の上に重なる案内・ポーズ・クリアの画面 |
| `Game Over` / `All Clear` | 盤の代わりに出る画面（Retry・Title） |

- 画面のファイルは `Snake Title.uxml` / `Snake Game.uxml` / `Snake Paused.uxml` など、色・大きさは `Snake.uss`。どれも UI Builder でそのまま直せる
- ゲームのスクリプト（`SnakeGame.cs` など）は Graph Runner に付き、Game の画面の `board` の要素の中に蛇やタイルを描く
