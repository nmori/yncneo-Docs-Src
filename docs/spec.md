# 何ができるか？

ゆかコネNEOは、話した声を字幕にして、配信や VRChat に出すツールです。翻訳はしてもしなくてもかまいません。
やりたいことから探してください。

## やりたいことから探す

|やりたいこと|できること|ページ|
|:--|:--|:--|
|日本語の字幕だけ出す|翻訳せずに、話した言葉をそのまま配信の字幕にします。はじめての設定で「自分の言葉の字幕だけ出したい（翻訳しない）」を選ぶだけです|[はじめての字幕を出す](v3.0/guide/quickstart.md)|
|聞き間違いを直す（単語登録）|ゲーム名や名前の聞き間違いを、正しい言葉に直します。認識したあとの文を置き換える仕組みです|[辞書](v3.0/plugin/plugin_dictionary.md)|
|歌枠で歌詞を出す|リリックモーションで、歌詞を文字PVのように見せます。歌詞表示支援の再生にも合わせられます|[リリックモーション](v3.0/startup/startup_layout.md#lyric-motion)|
|コラボ配信で相手の字幕も出す|Discord で相手の字幕を受け取る・通話の相手の声を話した人ごとに字幕にする（お試し版）・同じ場所なら UDトークのサーバモードで受け取る|[Discord経由でコラボ](v3.0/cs/cs_colab_discord.md)・[UDトーク経由でコラボ](v3.0/cs/cs_colab_udtalk.md)|
|翻訳字幕を出す|話した言葉と、最大 4 か国語の訳を並べて出します。翻訳エンジンは目的に合わせて選べます|[無料で英語翻訳を出す](v3.0/cs/cs_en.md)|
|VRChat で会話をサポートする|VRChat のチャットボックスに字幕を出し、OSC でアバターやカメラも動かせます|[VRChatのチャットとつなぐ](v3.0/cs/cs_vrchat.md)|
|このPCの中だけで動かす|声も文字もネットに出さずに、認識と翻訳をこのパソコンの中で行います。選んだところとだけ通信します|[外部と通信をしたくない場合](v3.0/qa/network.md)|
|読み上げる|字幕を VOICEVOX・A.I.VOICE などの声で読み上げます|[読み上げ](v3.0/plugin/plugin_playvoice.md)|
|配信の見た目を変える|字幕テンプレートを選び、配信画面に合わせて大きさや位置を合わせます|[レイアウト](v3.0/startup/startup_layout.md)|

* 配信・収益化した配信・動画・切り抜きにご自由にお使いください。連絡は要りません。クレジットの表記は任意です（[利用規約](system_info.md)）。
* 上の「設定をさがす」に「単語登録」「歌枠」のような作業の言葉を入れると、合うプラグインやテンプレートを探して開きます（v3.2.3～）。

## 全体の流れ

ゆかコネNEOは、音声認識・翻訳・字幕表示・周辺ツールへの出力をつなぎます。
![Image title](images/totalmap.png)

## 具体的仕様

ゆかコネNEO でできることと、つなげられる相手の一覧です（v3.2.44 時点）。
版の番号が付いているものは、その版から使えます。**v3.2.32 以降は開発版**です（[ダウンロード](download.md)）。

|知りたいこと|答え|
|:--|:--|
|[声の入れ方](#spec-voice)|パソコンのマイク・ブラウザ・スマホなど。ネットに声を出さない方法もあります|
|[翻訳](#spec-translation)|話した言葉 ＋ 最大 4 か国語。無料で使えるものもあります|
|[読み上げの声](#spec-speech)|VOICEVOX・A.I.VOICE・CeVIO など|
|[字幕の見た目](#spec-design)|多言語・ゲーム風・縦書き・歌詞など|
|[つなげられるツール](#spec-tools)|OBS・わんコメ・VRChat・Discord・Twitch・YouTube など|
|[そのほか](#spec-others)|辞書・ルビ・AI・録画の字幕など|

### 声の入れ方 { #spec-voice }

|声の行き先|入れ方|
|:--|:--|
|**パソコンの中だけ**|●マイクから入力（簡易）：日本語・英語。窓を開かずに使えます（v3.2.18～）<br>●オフライン認識：日本語向け・英語向け・多言語のモデルから選べます（Haas・Kanaria・ReazonSpeech・Parakeet・Kotoba・Whisper・VOSK など）<br>●[Whisper音声認識](https://github.com/tyapa0/YukariWhisper)（tyapa0さん開発）<br>●[ゆーかねすぴれこ](https://harukei66494739.github.io/recognize/)（Haru_Keiさん開発）<br>●[Parapper](https://github.com/Parakeet-Inc/Parapper-ASR/)（Parakeet株式会社製）|
|**ブラウザのサービス**|●ブラウザ音声認識（Chrome / Edge）<br>●SpeechRecognitionWeb（ガムベックさん開発。ブラウザ音声認識のオプションで選びます）|
|**スマホのアプリ**|●[UDトーク](https://udtalk.jp/)（Shamrock Records,Inc製）|
|**そのほか**|●Windows 11 音声認識<br>●[ゆかりねっと](http://www.okayulu.moe/)（おかゆぅさん）と一緒に使う<br>●リモートより入力：SyncueSong などの配信の URL から（v3.2.18～）<br>●連携ツールのみ：ほかのツールから届いた文字を字幕にします|
|**相手の声・PC の音も**|●[Ch2 相手の声](v3.0/startup/startup_basic.md#ch2)：通話の相手や動画の声を、自分の声と同時に字幕にします（v3.2.40～）<br>●[Discord音声](v3.0/cs/cs_colab_discord_voice.md)：通話の相手の声を、話した人ごとに字幕にします（お試し版）|

どれを選ぶか迷ったら、[音声の入れ方](v3.0/startup/startup_basic.md#voice)を見てください。

### 翻訳 { #spec-translation }

|準備|翻訳エンジン|
|:--|:--|
|**無料・キーなし**|●ブラウザ翻訳（β）<br>●[オフライン翻訳（無料）](v3.0/startup/startup_option.md#offline-translation)<br>●[PLaMo 3 翻訳（オフライン）](v3.0/startup/startup_option.md#plamo3-translation)（v3.0.17～）<br>●共用翻訳（m2m100）<br>●Parapper翻訳（[Parapper](https://github.com/Parakeet-Inc/Parapper-ASR/) が必要）|
|**自分で用意する**|●[Google Apps Script 翻訳](v3.0/startup/startup_gas.md)<br>●ローカル翻訳（LM Studio など、自分で動かす翻訳）|
|**支援プラン①～**|●Google 翻訳v2<br>●Microsoft翻訳<br>●Microsoftローマ字変換<br>●共用翻訳（Algos）|
|**支援プラン③～**|●Google 翻訳V3<br>●DeepL API Pro<br>●Amazon 翻訳（アジア / EU）<br>●NAVER Papago<br>●OpenAI（GPT-4.1 / mini / nano・β）|
|**自分の API キー**|●Google・Microsoft・DeepL（Free / Pro）・NAVER Papago・OpenAI<br>●Google Gemini・Anthropic Claude・Grok・OpenRouter<br>●Tencent・Baidu（百度）・Alibaba<br>●[PLaMo・みらい翻訳・みんなの自動翻訳＠TexTra](v3.0/startup/startup_option.md#user-key-engines)（利用条件への同意が必要）|

* 支援しなくても、字幕も翻訳も使えます。支援プランは、みんなで支える翻訳サーバを使えるようにする仕組みです（[支援について](v3.0/support/support_summary.md)）。
* Google の無料翻訳は終了しました。

### 読み上げの声 { #spec-speech }

[読み上げ](v3.0/plugin/plugin_playvoice.md)プラグインを追加すると使えます。

|用意するもの|使える声|
|:--|:--|
|**声のソフトを入れる**|●[VOICEVOX](https://voicevox.hiroshiba.jp/) / VOICEVOX Nemo<br>●[COEIROINK](https://coeiroink.com/)<br>●[AivisSpeech](https://aivis-project.com/)<br>●[SHAREVOX](https://www.sharevox.app/)<br>●[LMROID](https://lmroidsoftware.wixsite.com/nhoshio)<br>●[ITVOICE](https://booth.pm/ja/items/4374126)<br>●[A.I.VOICE](https://aivoice.jp/) / A.I.VOICE2<br>●[VOICEROID2](https://www.ah-soft.net/shopbrand/ct92/) / VOICEROID+ / ガイノイドTalk / 音街ウナTalk Ex<br>●[VOICEPEAK](https://www.ah-soft.com/voice/6nare/)<br>●[CeVIO](https://cevio.jp/) / [CeVIO AI](https://cevio.jp/products_cevio_ai/)<br>●[VoiSona Talk](https://voisona.com/talk/)<br>●[AITalk3](https://www.ai-j.jp/consumer/kantan3/)<br>●Voiceger（ずんだもん）|
|**声のソフトは要らない**|●[Irodori-TTS](v3.0/plugin/plugin_playvoice.md#irodori-tts)：自分で作った声で読みます。v5 の速い版は v3.2.32～<br>●VoxCPM：30 言語を読めます（v3.2.5～。はじめに約 5GB のダウンロード）<br>●Windows に入っている声（SAPI5）<br>●ブラウザの声|
|**ネットの声のサービス**|●VOICEVOX Cloud<br>●AivisSpeech Cloud<br>●CoeFont|
|**ほかの読み上げツールに任せる**|●[AssistantSeika](https://hgotoh.jp/wiki/doku.php/documents/voiceroid/assistantseika/assistantseika-001a)<br>●[棒読みちゃん](https://chi.usamimi.info/Program/Application/BouyomiChan/)（みちあきさん）<br>●[Softalk](https://www.vector.co.jp/soft/winnt/art/se412443.html)（CNCCさん）|

言語ごとに声を変える（v3.2.5～）、読み上げに合わせてアバターの口を動かす（v3.2.32～）こともできます。

### 字幕の見た目 { #spec-design }

|種類|こんなときに|
|:--|:--|
|多言語|話した言葉と翻訳を並べて出す|
|アバター表示対応|話している人の顔も一緒に出す。コラボ配信に|
|ゲーム|ゲームの会話画面のように出す|
|１行レイアウト・スクロール|画面を広く使いたい|
|リスト|これまでの字幕も残して見せる|
|レトロ|昔のゲームやパソコンのような見た目にする|
|遊び・カウンター連動|歌詞を文字PVのように見せる、言葉の回数を数えて遊ぶ|
|わんコメ連携|わんコメのテンプレートを字幕に使う|

見本と設定は[レイアウト](v3.0/startup/startup_layout.md)にあります。VR の中に浮かべて見るときは [VROverlay](v3.0/plugin/plugin_vroverlay.md) を使います。

### つなげられるツール { #spec-tools }

ほとんどは、[プラグイン](v3.0/plugin/index.md)を追加すると使えます。

|したいこと|つなげられる相手|
|:--|:--|
|**配信ソフトに字幕を出す**|●[OBS Studio](https://obsproject.com/ja/download)（[OBS5](v3.0/plugin/plugin_OBS5.md)。古い OBS は [OBS](v3.0/plugin/plugin_OBS.md)）<br>●[Streamlabs Desktop・N Air](v3.0/plugin/plugin_streamlabsnair.md)|
|**配信サイトとつなぐ**|●[Twitch](v3.0/plugin/plugin_twitch.md)<br>●[YouTube](v3.0/plugin/plugin_youtube.md)<br>●[ニコニコ生放送](v3.0/plugin/plugin_niconama.md)|
|**コメントとつなぐ**|●[わんコメ](https://onecomme.com/)（アスティさん）<br>●[HTML5コメントジェネレータ](https://seesaawiki.jp/fcg/)（kilinさん）<br>●[HTML5コメントジェネレータ改](http://twinstraycat.kagome-kagome.com/commegene/commentgenerator_kai)（彼岸扇花さん）<br>●[コメントスクリーン](v3.0/plugin/plugin_comscr.md)|
|**VR・メタバースで話す**|●[VRChat](v3.0/cs/cs_vrchat.md)<br>●[cluster](v3.0/plugin/plugin_clustertransfer.md)<br>●[VirtualCast](v3.0/plugin/plugin_vcas.md)<br>●[Resonite](v3.0/plugin/plugin_neosvr.md)|
|**アバターを動かす**|●[VTube Studio](v3.0/plugin/plugin_VtubeStudio.md)（DenchiSoftさん）<br>●[バーチャルモーションキャプチャー](https://vmc.info/)（あきらさん）<br>●[VaNiiシリーズ](https://sabowl.sakura.ne.jp/gpsnmeajp/)（gpsnmeajpさん）<br>●[OSC を受けられるアプリ](v3.0/plugin/plugin_osctext.md)（v3.2.44～）|
|**通話・会議・仕事で使う**|●[Discord](v3.0/plugin/plugin_dicord.md)<br>●[Zoom](v3.0/plugin/plugin_zoom.md)<br>●[Slack](v3.0/plugin/plugin_slackwebhook.md)<br>●[Teams](v3.0/plugin/plugin_teamswebhook.md)<br>●[Notion](v3.0/plugin/plugin_notion.md)|
|**手元のボタンで操作する**|●[Stream Deck](v3.0/cs/cs_streamdeck.md)<br>●[ホットキー](v3.0/plugin/plugin_hotkey.md)<br>●[MIDI 機器](v3.0/plugin/plugin_midiinput.md)|
|**ゲームの解説をする**|●[MTGA自動解説ツール](https://github.com/poslogithub/binary-dist/tree/main/mtga-commentary-automation)（ぽsさん）|
|**AI エージェントから操作する**|●[MCP サーバー](v3.0/plugin/plugin_mcpserver.md)（Claude Code・VS Code・Cursor など。v3.0.7～）|

### そのほか { #spec-others }

|できること|説明|
|:--|:--|
|[辞書](v3.0/plugin/plugin_dictionary.md)・[ルビ](v3.0/plugin/plugin_ruby.md)|聞き間違いを直す、漢字にふりがなを付ける|
|[声でコマンド](v3.0/plugin/plugin_commander.md)|話した言葉をきっかけに、場面の切り替えなどを動かす（v3.2.21～）|
|[AI との会話](v3.0/plugin/plugin_GPT3.md)|AI に返事をさせる、口調を変える。ネットに送らない「この PC の AI」は v3.2.35～|
|[AI に絵を描かせる](v3.0/plugin/plugin_aiimage.md)|話した言葉をきっかけに、AI が絵を描く（v3.2.44～）|
|[字幕だけのウィンドウ](v3.0/startup/startup_basic.md#ear)|本体を隠して、字幕だけを小さな窓で見る（v3.2.40～）|
|[字幕をファイルに残す](v3.0/plugin/plugin_exporter.md)|SRT・VTT など、動画編集で使える形で書き出す|
|録画に字幕を付ける|録画の隣に字幕を保存する、録画から字幕を作る（v3.2.31～）|

## 翻訳の種類について

![翻訳リスト](v3.0/support/images/support_countermap.jpg)

* この図は支援プランごとの目安です。いま使えるエンジンは、上の[翻訳](#spec-translation)の表を見てください。
* 支援については、 [こちら](v3.0/support/support_summary.md)をご覧ください。
