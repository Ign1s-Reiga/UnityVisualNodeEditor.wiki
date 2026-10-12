ADV（ノベル・アドベンチャー）では、会話の中身を [Yarn Spinner](https://yarnspinner.dev/) に書き、グラフはチャプター・ルート・シーン・フラグ・セーブを受け持つ。
連携は任意で、Yarn Spinner が入っていないプロジェクトではコンパイルされない。

## 必要なもの

- Yarn Spinner for Unity 3.x（パッケージ `dev.yarnspinner.unity`。開発では 3.2.8 で確かめている）。2.x は対象外
- 入れると、このパッケージの `Integrations/YarnSpinner` が自動で有効になる

## 始め方（ADV Starter）

1. Yarn Spinner for Unity 3.x を入れる
2. `Assets > Create > Visual Node Editor > ADV Starter` で、選んでいるフォルダにひな形を作る
   - グラフ `ADV.asset`
   - Yarn スクリプト `ADV.yarn`（Chapter1 / Chapter2 / GoodEnd / NormalEnd。Chapter1 の選択肢で `$Affection` を増やす）
   - Yarn プロジェクト `ADV.yarnproject`（そのフォルダ・親のフォルダに無ければ）
3. Title と Story のシーンを作り、グラフの Scene ノードに入れる（検証の警告と Pick Scene… / Create Scene… のボタンで案内される）
4. Story のシーン: `GameObject > Yarn Spinner > Dialogue System` を置き、その Dialogue Runner の Yarn Project に作ったプロジェクトを入れ、
   同じ GameObject に `Add Component > Visual Node Editor > Yarn Graph Bridge` を足す。
   Yarn の変数を Blackboard と共有する Graph Variable Storage も自動で設定される。セーブ用に Auto Save Slot（例: `auto`）を入れてもよい
5. Title のシーン: ボタンに Graph Event Button を付け、「はじめから」は Raise `NewGame`、「続きから」は Load（スロット `auto`）
6. グラフのツールバーの Play で動かす

ひな形のグラフ:

```
Entry → [Scene: Title] ─(NewGame)→ [Scene: Story] ─(自動)→ [Container: Story] ─(Ending)→ [Scene: Title]
Story の中: Entry → [Dialogue: Chapter1] → [Dialogue: Chapter2] ─(Done, Affection >= 3)→ [Dialogue: GoodEnd] → Exit (Ending)
                                                               └(Done)→ [Dialogue: NormalEnd] → Exit (Ending)
Blackboard: Affection（Int、0）
```

2 つ目のひな形を同じプロジェクトに作ると、Yarn のノード名が重ならないようにファイル名を頭に付ける（例: `ADV1_Chapter1`）。

## グラフでできること

| やりたいこと | 使うもの |
|---|---|
| Yarn のノードを流れの中で再生する | `ADV/Dialogue` ノード |
| フラグでルートを分ける | Event ノードの条件（`Affection >= 3` など。同じ名前の Event を条件違いで並べる） |
| フラグを満たしたら自動で進む | Event ノードのトリガー Automatic |
| Yarn からグラフを動かす | Yarn のコマンド `<<graph_event 名前>>`（すぐ）/ `<<graph_next 名前>>`（会話が終わったら） |
| フラグを Yarn と共有する | Blackboard のパラメータ `Name` = Yarn の `$Name` |
| セーブ・ロード | Graph Event Button の Save / Load、Yarn Graph Bridge の Auto Save Slot |

## Dialogue ノード

- 待機ノード。**Yarn Node**（再生する Yarn のノード名）と **Complete Event**（会話が終わったときに起こすイベント名、既定 `Done`）を持つ
- Yarn Node は入力欄と「▾」のメニュー（プロジェクトの Yarn ノード名）で選ぶ
- タイトルが空なら Yarn のノード名を表示する
- 振る舞い（[[ノードの振る舞い]]）も付けられる

## 会話の進み方（Yarn Graph Bridge）

Dialogue Runner と同じ GameObject に付ける。

- Runner が Dialogue ノードに入ったら、その Yarn ノードで会話を始める
- 会話が終わったら、次の順に試す:
  1. 会話の中で `<<graph_next 名前>>` があれば、その名前で Raise
  2. なければ Complete Event（既定 `Done`）で Raise（条件付きの Event で分岐できる）
  3. どちらも無ければ Advance（Dialogue → Dialogue と直接繋いだ一本道）
  4. どれもできなければ警告を出して留まる
- `<<graph_event 名前>>` はすぐ Raise する（演出の合図など。それで Dialogue ノードを離れれば会話は止まる）
- Dialogue ノードを離れたとき（自動遷移・外からの Raise など）、まだ会話中なら止める
- Yarn プロジェクトにそのノードが無いときは、始めずに警告を出し、会話が終わったときと同じく次へ進む
- **Auto Save Slot** を入れると、Dialogue ノードに入るたびにそのスロットへ保存する（「続きから」用）
- **Graph** を空にすると、実行中のどれかのグラフに繋ぐ

```yarn
title: Chapter1
---
Alice: どっちへ行く？
-> 森へ
    <<set $Affection += 1>>
    <<graph_next ToForest>>
-> 街へ
    <<graph_next ToTown>>
===
```

## 変数の共有（Graph Variable Storage）

Dialogue Runner の Variable Storage に設定する（Yarn Graph Bridge を足すと自動で設定される）。

- Yarn の `$Name` は Blackboard のパラメータ `Name` と同じもの。条件付き遷移・Play 中の Blackboard・セーブがすべて同じ値を見る
- 型の対応: Bool ↔ bool、Int ↔ 数（書くときは四捨五入し、整数でなければ警告）、Float ↔ 数、String ↔ 文字列
- Blackboard に無い変数（Yarn だけで使う変数・訪問回数など）は Runner の `Extras` に置かれ、セーブに含まれる
- エディタの検証で、同じ名前の Blackboard のパラメータと Yarn の変数の型が合わなければ警告する

## 中断と再開

Yarn はノードの途中から再開できないので、会話の途中でセーブすると、ロードしたときにその会話の最初から（入る前のフラグで）やり直す。

## Yarn Spinner とゲーム側に任せるもの

既読管理・バックログ・オート / スキップ・立ち絵などは、Yarn Spinner の Presenter とゲーム側で行う。

## 検証

- Yarn のノード名が空の Dialogue ノード
- プロジェクトに Yarn Project が 1 つも無い / どの Yarn Project にも無いノード名
- Blackboard と Yarn の変数の型の不一致
