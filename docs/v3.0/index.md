# 画面の地図と早見表

「あの設定、どこだっけ？」のときに開くページです。画面の説明は v3 のものです（[版の確かめ方](../versions.md)）。

<div class="purpose-grid">
  <a href="guide/quickstart/" class="purpose-card">
    <div class="purpose-icon">⏱️</div>
    <h3>はじめての字幕を出す</h3>
    <p>ボタン 1 つから始めます</p>
  </a>
  <a href="guide/wakaba/" class="purpose-card">
    <div class="purpose-icon">🔰</div>
    <h3>わかばモード</h3>
    <p>設定が多くて迷う方へ。必要なものだけの画面</p>
  </a>
  <a href="qa/troubleshooting/" class="purpose-card">
    <div class="purpose-icon">🩹</div>
    <h3>字幕が出ない・困った</h3>
    <p>図をたどって原因を見つける</p>
  </a>
</div>

## 画面の地図

<figure class="guide-figure"><img src="../images/guide/screen_map.svg" alt="上のタブと、その中の画面。ホーム、運用、音声と翻訳、字幕デザイン、プラグイン、支援、設定、困ったとき"></figure>

場所が分からなくなったら、右上の **設定をさがす** にやりたいことを入れて **Enter**。その場所まで連れていってくれます。

## 目的から探す

| したいこと | ページ |
|:--|:--|
| 英語の訳を出したい | [無料で英語翻訳を出す](cs/cs_en.md) |
| もっと自然な訳にしたい | [支援版で高品質翻訳](cs/cs_en_sp.md) |
| 配信ソフトに出したい | [配信ソフトに取り込む](cs/cs_import_obs.md) |
| VRChat で使いたい | [VRChatのチャットとつなぐ](cs/cs_vrchat.md) |
| 見た目を変えたい | [レイアウト](startup/startup_layout.md) |
| 声で読み上げたい | [読み上げ](plugin/plugin_playvoice.md) |
| 聞き間違いを直したい | [辞書](plugin/plugin_dictionary.md) |
| 声をネットに出したくない | [外部と通信をしたくない場合](qa/network.md) |
| 設定の意味を知りたい | [標準設定項目](startup/startup_basic.md) / [オプション設定](startup/startup_option.md) |

## 最近うれしくなったこと

| できるようになったこと | 版 |
|:--|:--|
| 聞き間違いを、字幕ログからその場で直して覚えさせる | 3.2.31 |
| マイクが抜けても、自動でつなぎ直す | 3.2.31 |
| 録画したファイルから、字幕を作る | 3.2.31 |
| 配信の前に、守ることをチェックリストで確かめる | 3.2.23 |
| 話した言葉で、シーンや設定を切り替える（[声でコマンド](plugin/plugin_commander.md)） | 3.2.21 |
| はじめての人向けの[わかばモード](guide/wakaba.md) | 3.2.18 |

ほかの変更は[更新履歴](../qa/history.md)にあります。

## v2.3 から上げる方へ

設定の引き継ぎで、**1 回だけ押すボタン**があります。先に [v2.3 → v3 の移行](../mig/mig_neo_v3.0.md) を読んでください。

## 作る方・AI エージェントの方へ

* 自分のツールとつなぐ → [本体内蔵API](tech/tech_api_neo.md) / [プラグイン系API](tech/tech_api_plugin.md)
* 仕組みや細かい不具合を調べる → [技術者向けのトラブルシュート](tech/tech_troubleshooting.md)
* AI に読ませる → [検索インデックス](ai_docs/INDEX.md) / [MCP で使う（英語）](ai_docs/AGENTS.md)
