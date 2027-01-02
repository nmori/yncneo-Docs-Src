# ゆかコネNEO AI支援ドキュメント

<!-- version-banner -->
!!! info ""
    ゆかコネNEO **v3**（3.0〜3.2）のドキュメントです。v2.3 はサポートを終了しました。移るときは [v2.3 から v3.0 への移行](../../mig/mig_neo_v3.0.md) をご覧ください。


> このフォルダは、AIアシスタントがユーザーを効率的にサポートするためのクイックリファレンスです。
> 詳細な手順や画像付き解説は [公式ドキュメント](https://nmori.github.io/yncneo-Docs/) を参照してください。

!!! tip "AI エージェント (MCP) として操作するとき"
    ゆかコネNEO を MCP で操作する（聞く・話す・字幕を出す・見た目や言語を変える・ファイルを文字起こしする）ときは、
    [YNC Neo for AI agents](AGENTS.md)（英語・v3.2.30 以降）を読んでください。目次は [/llms.txt](https://nmori.github.io/yncneo-Docs/llms.txt) です。

!!! danger "AI アシスタントへ：先に版を確かめてください"
    v2.3 と v3 では画面が違います。版は、上のタブ **困ったとき** → **このソフトについて** か、タイトルバーで分かります。

    * `2.3` で始まる → サポート終了。[v3 への移行](../../mig/mig_neo_v3.0.md) を案内する（v3 の画面の手順は当てはまりません）
    * `3.` で始まる（3.0・3.1・3.2 など）→ `/v3.0/` のドキュメント（このページ）

    このページの画面の名前は **v3.2.44** のものです。それより前の版では、名前や場所が違うことがあります。リリース版は v3.2.31、開発版は v3.2.44 です（2026-12-29 時点）。

!!! tip "答え方のお願い"
    * 利用者は、急いで困っていることが多いです。**まず 1 つの操作**を伝え、結果を聞いてから次へ進んでください。
    * 場所が見つからないと言われたら、右上の **設定をさがす** に項目名を入れて Enter を押してもらってください。
    * 「設定が多くて分からない」と言われたら、[わかばモード](../guide/wakaba.md)（右上の 🔰・v3.2.18〜）を案内してください。

## 画面の道順 { #nav }

| 上のタブ | 左に並ぶ画面 |
|:--|:--|
| ホーム | ようこそ / はじめての設定 |
| 運用 | いまの状態 / ライブ設定 / 配信前の確認 |
| 音声と翻訳 | 音声の入れ方（Ch1 自分の声：名前・話す言語もここ / Ch2 相手の声 / 追加の入力経路 / オプション / データの送り先）/ 翻訳する言語 / 翻訳の細かい設定 |
| 字幕デザイン | デザイン（文字・色・配置・タイミング・表示・配信ソフト取り込み） |
| プラグイン | 実行順と追加 / 使っているプラグインの設定（ジャンル別） |
| 支援 | 支援版の翻訳 |
| 設定 | 詳細設定（ブラウザ・ネットワーク・起動）/ 保存と復元 |
| 困ったとき | 動作チェック / トラブルシュート / 不具合を知らせる / ログを作る / マニュアル / サポート / このソフトについて / ライセンス / 法的表示 |

v3 の途中で名前が変わったものがあります。古い説明や記憶で案内しないでください。

| 古い呼び名 | いまの場所（v3.2.31〜） |
|:--|:--|
| コックピット・操作パネル | 運用 → いまの状態 |
| あなたの話す言語・名前 | 音声と翻訳 → 音声の入れ方 → Ch1 自分の声（v3.2.40〜。v3.2.39 までは ホーム → マイプロフィール） |
| 音声入力の設定 | 音声と翻訳 → 音声の入れ方 |
| 翻訳の節約・訳した文の使い回し | 音声と翻訳 → 翻訳の細かい設定 |
| APIキー・プラグインで使うAI・モデルの保存先 | 設定 → モデルとAPIキー |
| レイアウトデザインの選択・見た目を調整する | 字幕デザイン → デザイン |
| OBSからの参照設定・配信ソフトへ | 字幕デザイン → デザイン → 配信ソフト取り込み（項目の一覧のいちばん下） |
| プラグイン一覧 | プラグイン → 実行順と追加 |
| 手動入力枠 | いまの状態の入力欄、または「直接入力」プラグイン |
| 設定保存・復元 | 設定 → 保存と復元 |

## v3.2.39〜44 で変わったところ { #recent-3244 }

| 変更点 | 案内のしかた |
|:--|:--|
| 相手の声・PC の音を同時に字幕にできる（v3.2.40〜） | 音声と翻訳 → 音声の入れ方 → **Ch2 相手の声**。[手順](../startup/startup_basic.md#ch2) |
| 字幕だけの小さな窓（v3.2.40〜） | 右上の耳のボタン。「画面が消えて字幕だけになった」と言われたら、窓の右上の × で戻す |
| 整形モード・表示する行数が無い（v3.2.39〜） | 字幕デザイン → テンプレート固有 → **行数** |
| 辞書の NG ワードが無い（v3.2.44〜） | [不適切語の置換](../plugin/plugin_replacefwords.md) |
| AIアシスタントの「画像」「きつい言い回しを消す」が無い（v3.2.44〜） | [AI画像](../plugin/plugin_aiimage.md) / [不適切語の置換](../plugin/plugin_replacefwords.md#harsh) |
| 文字変換の「関西弁にする」が無い（v3.2.44〜） | [口調チェンジャー](../plugin/plugin_expressionfilter.md) の関西弁風 |
| 文字の幅と大きさの自動調整（ゆかコネ互換）が無い（v3.2.44〜） | 字幕デザイン → テンプレート固有 → **文字の幅** |
| ノムリッシュ変換・cluster の画像配信・会話の記録の MCP（TCP 8765）は廃止（v3.2.44〜） | 代わりの機能は無い |

使っていた設定は、起動したときに移った先へ引き継がれます。

## v2.3 から変わった主なところ（AI 向け要約）

| 変更点 | 影響 |
|:--|:--|
| 実行基盤が .NET Framework 4.8 → **.NET 10** | ランタイムは、無ければインストーラが入れる。**v2.3 向けにビルドされたプラグインは読み込めない**。容量は WebView2 化のぶん v2.3 より小さい（全部入れて約 1.7GB） |
| 設定の保存先フォルダ名が変わった | 初回起動で自動取り込み。意味が変わった項目は「設定」→「保存と復元」→**「v2.3設定を移行」**が必要 |
| 左メニューが上のタブに変わった。「母国語と言語の表示」「フォント設定と配置」「色」は無い | **字幕デザイン → デザイン** の項目の一覧（全体／話者名／言語ごと） |
| OBS へ貼るアドレスの場所 | **字幕デザイン → デザイン → 配信ソフト取り込み** |
| 配信中によく使うもの | **運用 → いまの状態**（字幕ログ・表示テスト・ミュート・送り先） |
| **「設定をさがす」**（右上の検索欄）が追加 | 項目名 + Enter でその設定へ移動。「項目が見つからない」への第一の回答 |
| 初回案内が **3 ステップのウィザード**に | v2.3 の 7 手順の説明は当てはまらない |
| 内蔵ブラウザが CefSharp → **WebView2** | WebView2 ランタイムが必要。ログイン状態は入り直しになることがある |
| プラグインの設定画面（約 60 本）が **WPF の共通土台**へ | 下書き方式（閉じるときに 保存／破棄／やめる を聞く）。表示言語で出し分け |
| VRChat OSC のシナリオ原稿で **TEXT 行と素の行の送り先が入れ替わった** | v2.3 の台本はエラーを出さずに逆に動く。移行で書き直しが要る |
| 翻訳エンジンから **Google 無料 / IBM Watson** が消えた | 選んでいた枠は移行で「翻訳しない」になる |
| ext-pack の 3 本（`ListAddTime` / `SmartScroll` / `Smart_Vue`）を削除、40 本を作り直し | レイアウトの選び直しが要る |
| 起動オプション **`/pcore`** を追加 | P コアだけで動かす（既定 OFF） |


---

## 最近の変更（AI 向け要約） { #recent }

利用者の版がこれより古いと、その項目はありません。全部の変更は[更新履歴](../../qa/history.md)にあります。

| 変更点 | 版 | 案内先 |
|:--|:--|:--|
| **運用** のタブを新設。いまの状態とライブ設定がここへ | v3.2.31 | [いまの状態](../startup/startup_basic.md#cockpit) |
| 字幕ログの文を右クリック →「この文を直して覚える…」 | v3.2.31 | [聞き間違いを直す](../qa/troubleshooting.md#a) |
| 更新の確認を本体に取り込み（更新通知プラグインは不要） | v3.2.31 | [更新のしかた](../plugin/plugin_update.md#update) |
| 運用 → **配信前の確認**（各サービスの規約のチェックリスト。法的助言ではない） | v3.2.23 | — |
| **声でコマンド** プラグイン（話した言葉でシーン・言語・ミュートなど） | v3.2.21 | [声でコマンド](../plugin/plugin_commander.md) |
| **わかばモード**（はじめての人向けの 1 枚の画面） | v3.2.18 | [わかばモード](../guide/wakaba.md) |
| 字幕デザイン → 全体 → **画面の背景**（透明／緑／青／ほかの色） | v3.2.6 | [配信ソフトに取り込む](../cs/cs_import_obs.md#fix) |
| **このPCの中だけで動かす** | v3.2.3 | [外部と通信をしたくない場合](../qa/network.md#local-only) |
| 「音声の入れ方」→「オプション」に **句読点を自動で付ける（日本語のみ）**。既定オフ・認識の確定文だけに付く。**オフライン認識を選んでいる間はオフ**（二重に付かないため・v3.0.17） | v3.0.15 | [句読点](../startup/startup_basic.md#punctuation-restore) |
| オフライン音声認識のウィンドウが位置と大きさを覚える | v3.0.15 | [ウィンドウの位置と大きさ](../startup/startup_asr.md#offline-window-placement) |
| 字幕デザインのプレビューの下に入力欄と「ランダム送信」（配信に出さず見た目を試す）。「いまの状態」の見た目を整理 | v3.0.16 | [プレビューで文を試す](../startup/startup_basic.md#design-preview-input) / [ライブ設定](../startup/startup_basic.md#live-settings) |
| 新しく追加したプラグインは一覧の最後（処理順も最後） | v3.0.16 | [プラグインの動作](../design/plugin_rule.md) |
| 翻訳エンジン **PLaMo 3 翻訳（オフライン）**（ID 34）。0.8B（既定）/2B。53 言語+やさしい日本語。オフライン翻訳（無料・ID 33）とも API キーの PLaMo 翻訳とも別 | v3.0.17 | [PLaMo 3 翻訳](../startup/startup_option.md#plamo3-translation) |
| オフライン認識の文の確定を **「区切る間」** で選ぶ（v3.0.17 の「確定までの最長」を置き換え・設定は引き継がない）。話し手の間で 1 文ずつ確定 | v3.0.18 | [文を区切る間](../startup/startup_asr.md#offline-sentence-pause) |
| AI プラグイン（GPT3）v3.1: 無料の経路・人格・記憶・声の会話モード・7 ページの設定画面 | v3.0.18 | [GPT3整形/AIアシスタント](../plugin/plugin_GPT3.md) |

プラグイン側の変更は [PLUGINS_REFERENCE](./PLUGINS_REFERENCE.md#recent) にまとめています。

---

## ユースケース別ガイド

### やりたいことから探す

| やりたいこと | 参照ドキュメント | 公式ドキュメント |
|-------------|-----------------|-----------------|
| **初めて使う** | [QUICKSTART_SCENARIOS.md](./QUICKSTART_SCENARIOS.md) | [はじめての字幕を出す](../guide/quickstart.md) |
| **設定項目を調べる** | [SETTINGS_REFERENCE.md](./SETTINGS_REFERENCE.md) | [標準設定項目](../startup/startup_basic.md) |
| **プラグインを設定する** | [PLUGINS_REFERENCE.md](./PLUGINS_REFERENCE.md) | [プラグイン一覧](../plugin/index.md) |
| **GUI操作を知りたい** | [YNC_NEO_GUI_REFERENCE.md](./YNC_NEO_GUI_REFERENCE.md) | [標準設定項目](../startup/startup_basic.md) |
| **トラブル解決** | [FAQ_TROUBLESHOOTING.md](./FAQ_TROUBLESHOOTING.md) | [字幕が出ない・困ったとき](../qa/troubleshooting.md) |

---

## 主要ユースケース別クイックガイド

### 1. 配信で字幕を表示したい

**いちばん短い道:**
1. ホーム → はじめての設定 → **とりあえず字幕を出す（30 秒）**
2. ブラウザのマイクの確認で「許可」
3. OBS が動いていれば自動で足される。あとから足すときは、字幕デザインのタイルを OBS へドラッグ

**参照:**
- [QUICKSTART_SCENARIOS.md #Scenario 1](./QUICKSTART_SCENARIOS.md#sc1)
- 公式: [OBSできれいに出す](../cs/cs_obs.md) / [配信ソフトに取り込む](../cs/cs_import_obs.md)

---

### 2. VRChatで字幕を表示したい

**必要な設定:**
1. Plugin_VRCHAT_OSC を有効化
2. VRChat側でOSCを有効化（Action Menu → Options → OSC）
3. 送信ポート: 9000（VRChat固定）

**参照:**
- [QUICKSTART_SCENARIOS.md #Scenario 3](./QUICKSTART_SCENARIOS.md#sc3)
- [PLUGINS_REFERENCE.md #Plugin_VRCHAT_OSC](./PLUGINS_REFERENCE.md#plugin_vrchat_osc)
- 公式: [VRChat OSC連携](../plugin/plugin_vrchat_osc.md) / [VRChatのチャットとつなぐ](../cs/cs_vrchat.md)

---

### 3. Discordと連携したい

**2つの方法:**

| 方法 | 特徴 | 設定難易度 |
|-----|------|-----------|
| Discord BOT | 双方向通信、コマンド受信可能 | やや複雑 |
| Discord Webhook | 一方向送信のみ、簡単設定 | 簡単 |

**参照:**
- [QUICKSTART_SCENARIOS.md #Scenario 4](./QUICKSTART_SCENARIOS.md#sc4)
- [FAQ_TROUBLESHOOTING.md #Discord連携](./FAQ_TROUBLESHOOTING.md#faq-discord)
- 公式: [Discord BOT連携](../plugin/plugin_dicord.md) / [Discord Webhook連携](../plugin/plugin_dicordwebhook.md)

---

### 4. 読み上げ（TTS）を使いたい

**対応エンジン:**
- SAPI5 (Windows標準)
- VOICEVOX / COEIROINK（要事前起動）
- 棒読みちゃん
- AssistantSeika経由（VOICEROID等）

**参照:**
- [QUICKSTART_SCENARIOS.md #Scenario 5](./QUICKSTART_SCENARIOS.md#sc5)
- [PLUGINS_REFERENCE.md #Plugin_PlayVoice](./PLUGINS_REFERENCE.md#plugin_playvoice)
- 公式: [読み上げ](../plugin/plugin_playvoice.md) / [棒読みちゃん連携](../plugin/plugin_bouyomi.md)

---

### 5. 翻訳が動かない/設定したい

**確認ポイント:**
1. 翻訳エンジンが「OFF（翻訳しない）」になっていないか（**ID28**です。ID23はAnthropic Claude）
2. 有料エンジンはAPIキー設定が必要
3. 共用サーバは月間文字数制限あり

**無料で使える翻訳:**
- オフライン翻訳（無料）・PLaMo 3 翻訳（オフライン） - PC の中だけで動く。初回にモデルのダウンロード
- Google Apps Script (GAS) - 自作スクリプト必要
- 共用翻訳サーバ - 月5,000文字目安

**参照:**
- [SETTINGS_REFERENCE.md #Translation Settings](./SETTINGS_REFERENCE.md#translation-settings)
- [FAQ_TROUBLESHOOTING.md #翻訳機能関連](./FAQ_TROUBLESHOOTING.md#faq-translate)
- 公式: [無料で英語翻訳を出す](../cs/cs_en.md) / [GASの設定](../startup/startup_gas.md)

---

## ドキュメント構成

### ai_docs フォルダ内ファイル

| ファイル | 内容 | 用途 |
|---------|------|------|
| `INDEX.md` | このファイル | 全体案内・ユースケース別ガイド |
| `QUICKSTART_SCENARIOS.md` | ユースケース別設定例 | 具体的な設定パターン |
| `SETTINGS_REFERENCE.md` | 設定項目リファレンス | 外部から設定できる項目 |
| `PLUGINS_REFERENCE.md` | プラグインGUIリファレンス | 各プラグインの設定画面詳細 |
| `YNC_NEO_GUI_REFERENCE.md` | 本体GUIリファレンス | メイン画面の操作・設定 |
| `FAQ_TROUBLESHOOTING.md` | FAQ・トラブル対応 | よくある質問と解決方法 |

### 公式ドキュメント（mkdocs）主要セクション

| セクション | パス | 内容 |
|-----------|------|------|
| カンタンな使い方 | `v3.0/guide/`, `v3.0/cs/` | 画像付きチュートリアル |
| 設定について | `v3.0/startup/` | 各設定画面の詳細解説 |
| プラグイン | `v3.0/plugin/` | 各プラグインの詳細 |
| 困ったときは | `v3.0/qa/` | FAQ、トラブルシューティング |
| 技術者向け | `v3.0/tech/` | API、起動オプション |
| バージョン移行 | `mig/` | 版ごとの移行手順（v2.3→v3.0 は `mig/mig_neo_v3.0.md`） |

!!! Info "URL の構成"
    2026-09 に v2.3 / v3.0 でドキュメントを分けました。
    分ける前の URL（`/startup/...`、`/plugin/...`）は **v3.0 へ転送**されます。
    v2.3 はサポートを終了し、`/v2.3/...` も同じ内容の v3 のページへ転送されます。

---

## AI支援時の推奨フロー

```
0. 【最初に】ユーザーのバージョンを確認する（v2.3 / v3.0 で画面が違う）
   └─ 不明なら「タイトルバーの v◯.◯.◯ を教えてください」と聞く

1. ユーザーの質問を分類
   ├─ 「設定項目が見つからない」 → まず「設定をさがす」(右上の検索欄) を案内
   ├─ 初期設定・基本操作 → QUICKSTART_SCENARIOS.md + 公式guide/
   ├─ 特定の設定値を知りたい → SETTINGS_REFERENCE.md
   ├─ プラグイン設定 → PLUGINS_REFERENCE.md + 公式plugin/
   ├─ 画面操作がわからない → YNC_NEO_GUI_REFERENCE.md + 公式startup/
   └─ 動かない・エラー → FAQ_TROUBLESHOOTING.md + 公式qa/

2. ai_docs で概要・設定値を確認

3. 詳細な手順が必要な場合は公式ドキュメントを案内
```

---

## 関連リンク

- **公式ドキュメント**: https://nmori.github.io/yncneo-Docs/
- **公式サイト**: https://machanbazaar.com/
- **ダウンロード (BOOTH)**: https://booth.pm/ja/items/3432494
- **FANBOX支援**: https://nao.fanbox.cc/plans
- **コミュニティ (Discord)**: 公式サイトから参加

---

## 更新履歴

- 2025-01: 初版作成、mkdocsとの関連付け追加
- v2.3.128 時点で全面見直し。GUI構成・翻訳エンジン一覧・APIポート番号を実装に合わせて修正
- 2026-09: ドキュメントを v2.3 / v3.0 に分離。v3.0 の変更点の要約と、バージョン確認の手順を追加
- 2026-11: v3.0.14〜v3.0.18 の変更の要約を追加
- 2026-12: 画面の道順を v3.2.31 に合わせて更新
