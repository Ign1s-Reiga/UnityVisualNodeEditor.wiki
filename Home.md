# Visual Node Editor

Unity 6 向けの、ゲームの大まかな構成（シーン遷移・ゲームフロー・ステート・イベント・登場要素）をノードグラフで組み立てるエディタ拡張。
UPM パッケージ `net.reiga7953.visual-node-editor` として配布している。

組んだグラフは ScriptableObject（`NodeGraphAsset`）として保存され、そのままゲームの「シーン遷移表・ステートマシン」として動かせる。
ボタンからイベントを送るコンポーネント、フラグによる分岐、セーブ・ロード、Yarn Spinner を使った ADV（ノベル・アドベンチャー）の組み立てにも対応する。

## できること

- **流れを描く**: Entry・Scene・State・Event・Container（入れ子）・Note のノードを繋いで、ゲームの流れを 1 枚の図にする
- **そのまま動かす**: ツールバーの「Play」で、Build Settings への登録と Graph Runner の配置まで済ませて Play に入る
- **コードを書かずにボタンから進める**: UI Button に Graph Event Button を付けて、イベント名を選ぶだけ
- **フラグで分岐する**: Blackboard のパラメータと Event ノードの条件（`Affection >= 3` など）、条件を満たしたら自動で進む Event
- **ノードにいる間の処理を C# で書く**: State・Scene ノードに `NodeBehaviour`（`OnEnter` / `OnUpdate` / `OnFixedUpdate` / `OnExit`）を付ける
- **セーブ・ロード**: 今いるノードとパラメータをスロットに保存し、「続きから」で再開する
- **UI Toolkit の画面**: タイトル・ポーズなどの画面（UXML）をノードに付けると、Graph Screen Host がノードに合わせて出し替える。UI Builder に Graph Button・Graph Parameter Label を置くだけで画面がグラフに繋がる
- **スネーク・パズルを作る**: ひな形（グラフ・シーン・書き換えてよいゲームのスクリプト）を作る Snake Starter・Sliding Puzzle Starter。パネルの出し分け・スコアの表示・キーでのポーズはコード無しのコンポーネントで
- **2D アクションを作る**: ゴール・トゲ・コインは Graph Trigger 2D、敵・ボスは Graph Destroy Trigger、制限時間は Timer、チェックポイントは Graph Spawn Point 2D、やり直しは Scene ノードの Reload（コード無し）
- **ADV を作る**: Yarn Spinner の会話をグラフの流れの中に置く Dialogue ノードと、ひな形を作る ADV Starter（任意の連携）
- **翻訳する**: Unity Localization の訳した文字列の中にパラメータの値を出す Graph Parameters（任意の連携）。会話は Yarn Spinner の翻訳で
- **Play 中に確かめる**: 実行中のノードの強調、今いる場所と起こせる操作を出す「Now running」パネル、実行中のパラメータの値
- **AI エージェントから組み立てる**: エディタの中で MCP サーバーを動かし、Claude Code などからグラフを読み書き・検証できる（任意）

作らないもの: ロジックを全部ノードで書くビジュアルスクリプティング（Bolt / Unity Visual Scripting 相当）。ノードは構成図と骨組みのためのもので、処理は C# に書く。

## 動作環境

- Unity 6（6000.0 以降）。CI では 6000.0 / 6000.3 / 6000.4 / 6000.5 でコンパイルを確かめている
- Yarn Spinner 連携を使う場合は Yarn Spinner for Unity 3.x（任意。入れていなければ連携部分はコンパイルされない）
- 翻訳の連携を使う場合は Unity Localization 1.5 以上（任意。同じく入れていなければコンパイルされない）

## ページ

| ページ | 内容 |
|---|---|
| [[インストール]] | プロジェクトへの導入 |
| [[最初のグラフ]] | グラフを作ってボタンで進め、Play するまで（5 分） |
| [[エディタの使い方]] | ウィンドウの各部、ノードツリー、検索、Blackboard、整列、コピー・貼り付け |
| [[ノード一覧]] | 各ノードの役割と、待機ノード・通過ノードの違い |
| [[ゲームから動かす]] | Graph Runner、Graph Event Button、C# から Raise / Advance、シーンの読み込み |
| [[ノードの振る舞い]] | `NodeBehaviour` でノードにいる間の処理を書く |
| [[コンテナ]] | 入れ子のグラフ（サブグラフ）と出口 |
| [[パラメータと条件付き遷移]] | Blackboard、Event の条件、自動遷移 |
| [[セーブとロード]] | スロットへの保存と再開 |
| [[画面と入力を繋ぐ]] | ノードにいる間だけパネルを出す・パラメータを文字で出す・キーでイベントを送る |
| [[UI Toolkit の画面]] | 画面をノードに付ける（Create Screen… / Edit Screen）。UI Builder で画面を組み、グラフに繋がるコントロールを置く |
| [[スネークとパズル]] | スネークゲームとスライドパズルのひな形（ゲームの Starter） |
| [[2D アクション]] | ゴール・トゲ・コイン（Graph Trigger 2D）、敵・ボス（Graph Destroy Trigger）、制限時間（Timer）、チェックポイント（Graph Spawn Point 2D）、やり直し（Scene ノードの Reload） |
| [[ADV と Yarn Spinner]] | Dialogue ノード、Yarn Graph Bridge、変数の共有、ADV Starter |
| [[翻訳と Unity Localization]] | パラメータの値を訳した文字列に出す（Graph Parameters）、会話の翻訳、訳さない名前 |
| [[Play 中のデバッグ]] | 実行中のノードの強調、Now running パネル |
| [[問題の表示（検証）]] | グラフの検証ルールと、ワンクリックで直すボタン |
| [[MCP サーバー]] | AI エージェントからグラフを読み書きする |
| [[開発者向け]] | リポジトリの構成、新しいノード種別の追加、テスト、CI |

更新履歴はパッケージの [CHANGELOG](https://github.com/Ign1s-Reiga/UnityVisualNodeEditor/blob/main/Packages/net.reiga7953.visual-node-editor/CHANGELOG.md)、
設計の詳細はリポジトリの [docs/01-architecture.md](https://github.com/Ign1s-Reiga/UnityVisualNodeEditor/blob/main/docs/01-architecture.md) を参照。
