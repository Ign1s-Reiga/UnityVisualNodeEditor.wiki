Unity エディタの中で [MCP（Model Context Protocol）](https://modelcontextprotocol.io/) のサーバーを動かし、
Claude Code などの AI エージェントがグラフを読み・組み立て・検証し、Play 中の流れを確かめられるようにする。
範囲はグラフの操作だけで、エディタ全般の操作（任意のメニュー・シーンの編集など）はできない。

## 有効にする

1. `Edit > Preferences > Visual Node Editor` で **Enable MCP server** をオンにする（既定はオフ。ポートの既定は 8790）
2. Claude Code の `.mcp.json`（このリポジトリには同梱）に次を書く。設定画面にも同じものが出る

```json
{
  "mcpServers": {
    "visual-node-editor": { "type": "http", "url": "http://127.0.0.1:8790/mcp" }
  }
}
```

有効・ポートの設定はユーザーごと（`EditorPrefs`）で、プロジェクトには保存されない。

## 安全について

- 127.0.0.1 だけで待ち受け、ブラウザからの要求（localhost 以外の `Origin`）は断る
- それでも、有効にしている間は同じ PC のどのプログラムからでもグラフを書き換えられる。使うときだけ有効にする

## ツール

グラフはアセットのパス（`Assets/…/Flow.asset`）で、ノードは ID（`get_graph` で分かる）で指す。

| ツール | 内容 |
|---|---|
| `list_graphs` | プロジェクトのグラフ（パス・名前・ノード数） |
| `get_graph` | グラフの中身（ノード・エッジ・パラメータ・コンテナの出口） |
| `create_graph` | 新しいグラフを作る（Entry 入り） |
| `add_node` | ノードを作る（型は `Scene` / `State` / `Event` / `Container` / `Exit` / `Note` / `Entry` など）。親のコンテナ・位置・タイトル・イベント名・シーン・本文を指定できる |
| `update_node` | タイトル・イベント名・シーン・説明・本文・位置・トリガーと条件を変える。組み込み以外のノード型（Dialogue など）の値は `fields` |
| `remove_node` | ノードを消す（コンテナなら中身ごと） |
| `connect` / `disconnect` | エッジを足す・消す（ポートを省略すると `out` → `in`。コンテナの出力は出口の名前でも指せる）。足したエッジはそのノードの遷移の最後に付く（条件の無い Event は最後に繋ぐ） |
| `group_into_container` | 選んだノードをコンテナにまとめる |
| `add_parameter` | Blackboard にパラメータを足す |
| `validate_graph` | 問題の一覧（エディタの問題一覧と同じ） |
| `open_graph` | グラフをエディタのウィンドウで開く |
| `get_runtime_state` | Play 中、Runner の今いるノード・場所・起こせる操作・パラメータの値・セーブから入ったか（`enteredFromSave`） |
| `send_event` | Play 中、イベントを Raise（または Advance）する |

- 変更はエディタと同じ規則で行われ、1 回の呼び出しが 1 回の Undo になり、終わったらアセットを保存する
- 失敗したツールはプロジェクトを変えず、エージェントが直せる理由を返す

## 使い方の例（Claude Code）

```
Assets/Flow/Main.asset に、Title → Game → Result → Title と進むグラフを作って。
Game から Pause で Paused に行き、Resume で戻れるようにして。最後に検証して。
```

Play 中なら「今どこにいる？」「StartGame を送って」のように頼むと、`get_runtime_state` と `send_event` で確かめながら進める。

このリポジトリの `.claude/skills/` には、MCP で流れを組む `build-flow-with-mcp`、Play 中の流れを調べる `debug-flow-with-mcp` などのスキルもある（開発用。パッケージには入らない）。
