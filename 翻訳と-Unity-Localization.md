ゲームの文字の翻訳は、Unity の **Localization** パッケージ（画面の文字）と **Yarn Spinner**（会話）で行う。
このパッケージは翻訳の仕組み（文字列テーブル・言語の切り替え・CSV の書き出し / 読み込み・訳の抜けの確認）を持たず、
グラフのパラメータ（Blackboard）の値を訳した文字列の中に出す部品だけを足す。

部品は Unity Localization 1.5 以上（`com.unity.localization`）が入っているときだけ使える（`Integrations/Localization`。入れていなければコンパイルされない）。

## 準備

1. Package Manager で **Localization** を入れる
2. **Edit > Project Settings > Localization** で Localization Settings を作り、**Locale Generator** で言語（日本語・English など）を足す
3. **Window > Asset Management > Localization Tables** で String Table Collection（例: `UI`）を作る

## パラメータを訳した文字列に出す

[[画面と入力を繋ぐ]] の Graph Parameter Text の書式（`Score: {0}`）や、[[UI Toolkit の画面]] の Graph Parameter Label の書式は訳せない。
翻訳するゲームでは、Unity Localization の Smart Strings に値を入れる。

1. テキストに **Localize String Event** を付ける（Text・TextMeshPro を右クリック > **Localize**）。String Reference でテーブルのキーを選ぶ
2. テーブルでそのキーの **Smart** をオンにし、値の場所に `{graph.Score}` と書く

   | 言語 | 訳 |
   |---|---|
   | 日本語 | `スコア: {graph.Score}` |
   | English | `Score: {graph.Score}` |

3. String Reference の **Local Variables** の「+」から **Graph Parameters** を足し、名前を `graph`、Graph にグラフを入れる

これで、そのグラフを実行中の Graph Runner の値が出て、値が変わるたびに出し直される。Runner が動く前（エディタのプレビューを含む）は、グラフの初期値が出る。
Runner が止まっても、また Runner が始まるまでは最後の値のまま（結果の画面など。Graph Parameter Text と同じ）。リトライで同じ Runner をもう一度始めたときも、初期値に出し直される。
Graph を空にすると、実行中のどれかのグラフの値を出す。

UI Toolkit では、UI Builder で Label の text に Localized String のバインディングを足し、同じく Local Variables に Graph Parameters を足す。

### 書き方

Smart Strings の書き方がそのまま使える。数は選んでいる言語の書き方になる（3 桁の区切りなど）。

| 書くもの | 出るもの |
|---|---|
| `{graph.Score}` | 値 |
| `{graph.Gold:N0}` | 3 桁ごとに区切った整数 |
| `{graph.Time:0.0}` | 小数 1 桁 |
| `{graph.Cleared:クリア\|未クリア}` | Bool の値で選ぶ（true が前） |

グラフに無い名前を書くと Smart Strings の書式エラーになるので、打ち間違いに気づける（Graph が空のときは、Runner が動くまで分からないので空の文字）。

### 1 つだけ出す

パラメータ 1 つだけなら、Local Variables に **Graph Parameter** を足して名前を `score` にし、Graph と Parameter（グラフのパラメータから選べる）を入れて `{score}` と書いてもよい。

### たくさんの文字列で使う

文字列ごとに Local Variables を足す代わりに、全部の文字列から使えるようにできる。

1. **Assets > Create > Localization > Variables Group** で Variables Group を作り、**Graph Parameters** を名前 `graph` で足す
2. Localization Settings の String Database > Smart Format の **Persistent Variables Source** に、その Variables Group を名前 `global` で足す
3. 文字列に `{global.graph.Score}` と書く

## 会話を訳す（Yarn Spinner）

[[ADV と Yarn Spinner]] の会話は、Yarn Spinner の翻訳の仕組みを Unity Localization と繋いで訳す（ADV Starter は翻訳なしで作るので、次を足す）。

1. Yarn Project のインスペクタで **Add Line Tags to Yarn Scripts** を押す（会話の各行に `#line:` の ID が付く。訳はこの ID で引く）
2. 会話用の String Table Collection（例: `Dialogue`）を作り、Yarn Project の **Use Unity Localisation System** をオンにして **String Table Collection** に入れ、Apply を押す。
   会話の行が基本の言語のテーブルに入る
3. ADV Story のシーンの Dialogue System を選び、Dialogue Runner のインスペクタの **Add Unity Localised Line Provider** を押す。
   足された Unity Localised Line Provider の Strings Table に、同じテーブルを入れる
4. Localization Tables ウィンドウで、ほかの言語の訳を入れる（CSV や Google Sheets への書き出し・読み込みは Unity Localization の機能）

会話の中の `{$Affection}` は Blackboard のパラメータ `Affection` の値（Yarn の変数とパラメータは同じもの）なので、会話の中でもパラメータの値を出せる。

## 言語によって変えないもの

次のものは ID（グラフ・コード・Yarn・セーブが名前で引く）なので、訳さない。画面に出す文字だけを訳す。

- Event 名（`StartGame` など。Graph Event Button の Event 名は訳さず、ボタンの文字を Localize String Event で訳す）
- ノードのタイトル（UI Toolkit の Graph Node Panel がタイトルの並び `Round/Paused` で指す）
- パラメータの名前（`Score`。`{graph.Score}` の `Score` も訳さない）
- Yarn のノード名（Dialogue ノードが名前で指す）・セーブのスロット名

## 言語を切り替える

Localization の言語を切り替える（`LocalizationSettings.SelectedLocale` を変える、Locale Selector など）と、Localize String Event の文字は自動で出し直される。
パラメータの値はそのまま。

エディタのメニュー・インスペクタ・問題の一覧のメッセージは英語だけ（日本語にするかは未決）。

## ゲームの内容の確認

訳の抜けや、立ち絵・表情の割り当ての抜けをグラフの問題の一覧に出したいときは、[[問題の表示（検証）]] の「自分のゲームの確認を足す」を参照。
