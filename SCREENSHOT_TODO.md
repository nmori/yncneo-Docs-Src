# スクリーンショット撮り直しTODO

このファイルはドキュメント作成者向けのメモです。`docs/` の外に置いてあるため、サイトには公開されません。

**撮り直しの対象は `docs/v3.0/` 側だけ**です（`docs/v2.3/` は v2.3 時点の画面で凍結しているので、そのままにしてください）。
ページの該当箇所には `<!-- TODO(screenshot): ... -->` のコメントが入っています。撮ったらコメントを画像のリンクに置き換えてください。

## 2026-11-08 の撮り直し（v3.0.18 の Debug ビルド）

v3.0 のページに残っていた v2.3 の画面はほぼすべて差し替えました。

* 本体の画面: Debug ビルドの DevProbe（`http://127.0.0.1:<port>/api/dev/`）で撮影。ダークテーマ（既定）
  * `tab?i=&s=` で上のタブとその下の画面を開き、`layout?name=` で部品の位置を取り、`snap?file=` で PNG にする
  * 字幕のプレビューなど WebView2 の部分は `snap` では写らないので、窓ごと `PrintWindow` で撮る
  * 別窓（プラグインを追加・モデルの保存先と管理・ようこそ）も `PrintWindow` で撮る
* プラグインの設定画面: `Machan2017/tools/PluginSettingsProbe`（`<hostBin> <plugin.dll> <outDir> light`）で全プラグインを撮り直し、`docs/v3.0/plugin/images/v30/<略称>_<ページ番号>.png` に置いた（透明の余白は切り落とし）
* 写さないもの: Windows のユーザー名が入るパス・UDトークのユーザID・ネットワークアダプタ名はぼかした
* プラグインの「有効化」の画像（v2.3 のプラグイン一覧の 1 行）は廃止し、各ページは共通の手順（上のタブ「プラグイン」→「プラグインを追加」）と [プラグインの有効化](docs/v3.0/plugin/enabled.md) へのリンクにした

## 2 回目の撮り直し（同じ日）

設定を一時的に変えて、1 回目に撮れなかったものを撮った（撮影後に設定ファイルは控えから戻した）。

* ブラウザ音声認識・オフライン認識の窓、「音声の入れ方」のオプション欄（Chrome を選んで撮影）
* 「APIキーの設定」のオフライン翻訳・PLaMo 3 の欄（畳まれているのを UI Automation で開いた）
* ライブ設定の正規表現（見本のルールを一時的に置いた）
* テンプレートの表示例: 本体の窓を大きくして、デザイン画面のプレビューに文を流して撮った（`scratchpad/tpl.ps1` 相当）。字幕ウィンドウ（Chrome）は PrintWindow では写らない
* プラグインの右パネル・編集欄: PluginSettingsProbe の写しに「表の先頭行を選ぶ」「指定の文字までスクロールする」を足して撮った（設定フォルダに見本の行を置く）
* セットリスト再生・AI プラグインの「使う AI」: 本体で一時的に追加・ON にして撮った

## まだ撮れていないもの

| ページ | 必要な画像 | 撮れなかった理由・メモ |
|:--|:--|:--|
| v3.0/startup/startup_layout.md | アバター系テンプレートに話者画像を置いた状態 | 話者画像が無い状態（人の形の絵）で代用 |
| v3.0/plugin/plugin_setlistplayer.md | 曲の編集の映像プレビュー | 撮影方法の都合で黒く写る |
| v3.0/startup/startup_layout.md | わんコメテンプレートの表示例（2022 年撮影） | わんコメ側の画面 |
| v3.0/startup/startup_layout.md | 「ショート」（動きを控えめにする オン／オフ） | 違いは動きなので、静止画では伝わらない。動画なら可 |
| v3.0/startup/startup_layout.md | カウンター連動テンプレートの数えている途中 | 文は届いたが数が増えなかった（テンプレートを単独で開くと「数える言葉」が入らない）。待機中の画面で代用 |
| v3.0/cs/cs_colab_discord_voice.md | 「4. 字幕を出すチャンネルを選ぶ」で 🔊 を選んだところ | 本物の Bot とサーバーが要る |
| v3.0/cs/cs_import_obs.md | タイルを OBS へドラッグしているところ | マウスの操作中の画面なので手で撮る |

**公開していない画面**（設定フォルダの場所＝ユーザー名が入る、または撮影環境の情報が写るため）:
MIDI 入力「割り当て」、OBS 連携 WSv4「シーン切り替え」、Python 連携、わんコメ連携「わんコメから受信」、更新通知。

## 2026-12-26 の撮り直し（v3.2.37 の Debug ビルド）

* EXE 一式を別のフォルダへコピーし、`/config=<空のフォルダ>\` を付けて起動した。設定（user.config）は EXE の場所ごとに分かれるので、普段の設定や API キーは読まれない
* ただし `%APPDATA%\YukarinetteConnector` の `Template`・`Recognition`・`Backup` は共用で、起動すると**自分のプリセットの CSS も書き換わる**。先に控えを取り、終わったら戻すこと
* 窓は `PrintWindow`、画面の切り替えは DevProbe と UI Automation。プラグインの設定は PluginSettingsProbe
* 版は 3.2.37。ボタンなどの文が「このパソコン」から「このPC」に変わっている
* わかばモードは、分離したコピーでオフライン翻訳の利用条件に同意して撮った（マイクはミュート）
* `Recognition/dictionary_words.json` とレジストリ `YukarinetteConnectorNeo\TransServer` のポートも書き換わるので、一緒に控えて戻す

## 2026-12-26 の撮り直し 2 回目（v3.2.38 の Debug ビルド）

* 手順は上と同じ。リモート接続が切れている間は `PrintWindow` で本体を撮れない。つないだ状態で撮る
* 「テンプレートの見た目に戻す」などを押すと復元ポイントが `Backup` に増える。撮影後に、控えに無い分だけ消す
* 字幕デザインの文字が小さく写るときは、先に「テンプレートの見た目に戻す」を押す

**まだ v3.2.37 以前の画面のもの**

| 画像 | 理由 |
|:--|:--|
| support_enabled1 | 有効なプロモーションコードが要る（無いと警告が写る） |
| ts_plugins_v3 | 「翻訳・発話連携」を入れた状態で撮る |
| startup_asr_offline | オフライン認識の窓は、マイクを使うため撮らなかった |
| plugin_enabled_p2 | 別のツール（プラグイン設定ツール）の画面 |
| プラグインの一部（viewextend_emphasis・pcfont、regexp_live、regexp_color_p4、playsound_1、playvoice の一部、vrchat_osc_value、commander、dictionary_sections、dynamickeeptime_graph、setlistplayer、replacefwords、mtgcard_2） | 見本のデータや接続が要る |

## v3.2.44 で古くなった画像（未撮影）

説明文は v3.2.44 に合わせてある。画像だけが前の画面のまま。

| ページ | 画像 | 違うところ |
|:--|:--|:--|
| v3.0/startup/startup_basic.md | startup_voice_options.png | 「音声の入れ方」は、左の並びで選んだ区切りだけを出すようになった |
| v3.0/startup/startup_basic.md | （新規）Ch2 相手の声・字幕だけのウィンドウ | まだ画像が無い |
| v3.0/plugin/plugin_OBS5.md・plugin_OBSFile.md・plugin_twitch.md | obs5_6 / obsfile_4 / twitch_3 | 「まとめ方」の欄が共通になった |
| v3.0/plugin/plugin_replacefwords.md | replacefwords_1.png | 共用の辞書の行が増え、「きつい言い回し」のページができた |
| v3.0/plugin/plugin_ConvertString.md | convertstring_1.png | 「関西弁にする」が無くなった |
| v3.0/plugin/plugin_GPT3.md | gpt3_* | 左の一覧から「画像」が無くなった。「字幕の加工」の画像は外した |
| v3.0/plugin/plugin_aiimage.md・plugin_osctext.md | （新規）設定画面 | まだ画像が無い |
| v3.0/startup/startup_layout.md | 切り抜き文字などの表示例 | まだ画像が無い |
