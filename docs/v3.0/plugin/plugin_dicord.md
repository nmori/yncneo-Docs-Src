# Discord BOT連携プラグイン

<!-- version-banner -->
<p class="ver-note" markdown>v3 のページです。v2.3 の方は[こちら](../../v2.3/plugin/plugin_dicord.md)</p>


<div class="tips-box">
  <h4>このプラグインでできること</h4>
  <p>ゆかコネとDiscordを連携させ、以下のことができるようになります：</p>
  <ul>
    <li>あなたの音声認識結果をDiscordチャンネルに自動送信</li>
    <li>Discordチャンネルの会話をゆかコネに取り込み</li>
    <li>読み上げ音声をDiscordボイスチャンネルに流し込み</li>
  </ul>
</div>

<div class="purpose-grid">
  <a href="#_1" class="purpose-card">
    <div class="purpose-icon">⚙️</div>
    <h3>基本設定をする</h3>
    <p>Discord BOTの作成と連携設定</p>
  </a>
  <a href="#_2" class="purpose-card">
    <div class="purpose-icon">💬</div>
    <h3>使ってみる</h3>
    <p>実際の使い方と活用例</p>
  </a>
  <a href="#_3" class="purpose-card">
    <div class="purpose-icon">🔊</div>
    <h3>音声を流す</h3>
    <p>読み上げ音声をDiscordに流す</p>
  </a>
</div>

## 準備するもの

1. **Discordアカウント** - BOT登録に必要です
2. **Discord BOTの設定情報** - この後の手順で作成します
3. **書き込み先のDiscordチャンネル** - テキストチャンネルのIDが必要です

## 設定

上のタブ **プラグイン** → **実行順と追加** の一覧で、このプラグインの名前の右にある **「設定」** を押すと開きます。
画面は **3 ページ**に分かれていて、左の一覧で切り替えます（接続／送受信／話した人ごとの字幕 (お試し版)）。

!!! info "閉じるときの 3 択"
    設定は**下書き**として持たれ、「OK」か「適用」を押すまで動いているプラグインには効きません。
    変更したまま閉じようとすると「変更が保存されていません」と聞かれ、**［はい］保存して閉じる／［いいえ］破棄して閉じる／［キャンセル］閉じるのをやめる** から選べます。

### 接続

Discord の BOT として接続します。はじめての人は、上から順に進めてください。

![Discord 連携の設定 - 接続](images/v30/discord_1.png)

| 順番 | 項目 | すること |
|:--|:--|:--|
| 1. BOT を作る | 「Discord Developer Portal を開く」 | 開いたページで BOT を作り、トークンをコピーします。**「MESSAGE CONTENT INTENT」を必ずオン**にして「Save Changes」を押します（オフのままだと接続できません） |
| 2. トークンを貼る | トークン・「トークンを確かめる」 | 貼ってから押すと、BOT の名前が出ます。入力は伏せ字で表示されます |
| 3. サーバーへ招待する | 「BOT を招待する」 | あなたのサーバーへ入れる画面が開きます |
| 4. 字幕を出すチャンネルを選ぶ | 「チャンネルの一覧を読む」・チャンネル | 一覧から選びます。🔊 はボイスチャンネルです。一覧に出ないときは、Discord で「ID をコピー」した値を **チャンネル ID** に貼ります |
| 接続 | 「接続」「切断」 | つなぎます・やめます |
| トークンの管理 | 「保存されているトークンを消す」 | BOT を替えるときや、保存されている値を読めなくなったときに使います |

> ★ トークンは、このプラグインの設定ファイルへ残ります。持っている人はあなたの BOT として何でもできるので、共有のパソコンでは使い終わったら空にしてください。

### 送受信

何を Discord とやりとりするかを、流れの向きごとに決めます。使いたいものだけオンにします。

![Discord 連携の設定 - 送受信](images/v30/discord_2.png)

**① 話した内容 → Discord のチャンネル (文字)**

| 項目 | 説明 |
|:--|:--|
| ☑ 話した内容を Discord へ送る | 話した言葉を、「接続」で選んだチャンネルへ書き込みます。（既定：OFF） |
| ☑ 送るときに Discord の読み上げも使う | 既定：OFF |

**② Discord のチャット → 字幕**

| 項目 | 説明 |
|:--|:--|
| ☑ Discord の発言を受け取る | チャンネルに書かれた発言を字幕に出します。読み上げプラグインがあれば読み上げます。（既定：OFF） |
| ☑ 話した人の名前で分けて字幕に出す | 複数人で話している前提で、話した人ごとに分けます。（既定：OFF） |
| ☑ BOT の発言も受け取る | 既定：OFF |
| この名前を含む人だけ受け取る | 1 行に 1 つです。空なら、誰の発言でも受け取ります |

**③ 読み上げの声 → Discord のボイスチャンネル**

| 項目 | 説明 |
|:--|:--|
| Discord へ流す読み上げ | **流さない**／**すべて流す**／**受け取ったチャットだけ読み上げて流す** から選びます |
| ☑ Discord に流す読み上げは、この PC では鳴らさない | 二重に聞こえるときにオンにします。（既定：OFF） |
| 音量 | 1.00 でそのままです。（0.2～2.0倍。既定：1.0） |

> 読み上げる字幕が来たら、ボイスチャンネルに入って話します。しばらく無言が続くと、チャンネルから抜けることがあります。扱える音源は限られます (VOICEVOX 系など)。

**④ 話した人の写真**

| 項目 | 説明 |
|:--|:--|
| ☑ 話した人の写真が無ければ、Discord のアバターを使う | 話し手の画像が無い人に、Discord のアバターを使います。すでにある画像は上書きしません |

### 話した人ごとの字幕 (お試し版) { #voice-receive }

Discord のボイスチャンネルにいる人の声を、**話した人ごとに**文字にして、名前つきで字幕に出すページです（v3.2.0～）。
はじめて使うときは、先に [Discord の通話の声を字幕にする（お試し版）](../cs/cs_colab_discord_voice.md) の手順で準備してください。

!!! Warning "お試し版です・全員の同意が要ります"
    * まだ試験中の機能です。動きや設定は、予告なく変わったり無くなったりします。
    * 通話にいる人の声を文字にします。**使う前に、通話にいる全員の同意を得てください。**

#### 開き方

* 上のタブ **プラグイン** の左の並びで **Discord連携(bot)** を押し、**設定を開く** を押します。左の一覧で **話した人ごとの字幕 (お試し版)** を選びます。
* 上のタブ **音声と翻訳** の **Discord の通話の声（お試し版）** の行に **Discord連携の設定を開く** が出ているときは、それを押しても開きます。

#### 項目

| 項目 | 説明 |
|:--|:--|
| ☑ 通話の声を、話した人ごとに字幕にする (お試し版) | 「接続」したときに、**接続** のページで選んだボイスチャンネルへ Bot が入って、声を受け取ります。本体の **音声と翻訳** → **Discord の通話の声（お試し版）** と同じスイッチで、どちらで切り替えても両方が変わります。（既定：OFF） |
| ☑ 話した人ごとに文字にして字幕へ出す | 受け取った声を、このパソコンの中で文字にして字幕へ出します。字幕には、Discord のサーバーでの表示名が出ます。声は保存しません。（既定：ON） |
| 文字にするモデル | **精度優先: Haas-ja v1.5**（日本語だけ・約 910MB・v3.2.36～。それより前の版では Haas-ja v1.0・約 480MB）／**対話向け: Haas-ja v1.0 対話向け・Parakeet-ja 対話向け**（日本語だけ・v3.2.22～）／**速度優先: Whisper Base**（英語・スペイン語など多くの言語・約 160MB・軽い）。通話の相手が日本語だけなら精度優先、物音が文字になりやすいなら対話向け、海外の人がいるなら速度優先を選びます。（既定：精度優先） |
| 「モデルをダウンロードする」ボタン | 本体のオフライン認識の画面が、ダウンロードのために開きます。取得元・大きさ・保存先を確かめてから取り、終わったらその画面を閉じます。 |
| ☑ 始めたときにチャンネルへ知らせを書く | 受け取りを始めたときに 1 回だけ、チャンネルへ「【お試し版】ゆかコネNEO が、このボイスチャンネルの声を話した人ごとに文字にしています」と書き込みます。（既定：ON） |
| 受け取らない人のユーザー ID | 1 行に 1 人です。**あなた自身**など、ほかの方法で字幕にしている人の Discord のユーザー ID を入れます。 |
| ☑ 不具合の調査用: 声をファイルに残す | 話した人ごとの声を、このプラグインの設定フォルダの `DiscordVoiceTest` に保存します。うまく文字にならないときの調べもの用です。**ふだんはオフにしてください。**（既定：OFF） |

* 下の 5 つは、いちばん上のスイッチがオンのときだけ変えられます。
* モデルの 2 つは、**話した人ごとに文字にして字幕へ出す** がオンのときだけ選べます。

#### モデルの欄に出る文

**文字にするモデル** の下に、選んだモデルの様子が出ます。

| 出る文 | 意味・すること |
|:--|:--|
| 「認識のモデル: ダウンロード済みです。」 | そのまま使えます。本体のオフライン認識と同じものを使うので、二重にはダウンロードしません |
| 「★ 認識のモデル「…」がまだありません。」 | **モデルをダウンロードする** を押して取ります |
| 「★ 認識のモデルの保存先が見つかりません」 | 外付けのドライブに置いているときは、つないでください。または、本体の **モデルの保存先と管理** で保存先を選び直します |

#### 使い方の例

=== "日本語のコラボ相手"

    1. **通話の声を、話した人ごとに字幕にする** をオン
    2. **文字にするモデル** は **精度優先**（Haas-ja）
    3. **受け取らない人のユーザー ID** に、あなたのユーザー ID
    4. **OK** を押して、**接続** のページで **接続**

=== "海外の人がいる通話"

    1. **通話の声を、話した人ごとに字幕にする** をオン
    2. **文字にするモデル** は **速度優先: Whisper Base**
    3. モデルの欄に「まだありません」と出たら、**モデルをダウンロードする**
    4. **受け取らない人のユーザー ID** に、あなたのユーザー ID
    5. **OK** を押して、**接続** のページで **接続**

!!! tip "あなたのユーザー ID の調べ方"
    Discord の **ユーザー設定** → **詳細設定** で **開発者モード** をオンにし、自分の名前を右クリック → **ユーザーIDをコピー** を押します。
    入れないと、あなたの声がマイクと Discord の 2 回、字幕に出ます。

!!! info "あわせて使える設定"
    * 話した人の顔を字幕に出すには、**送受信** の **④ 話した人の写真** をオンにします（v3.2.4～）。
    * ゆかコネをミュートしている間は、Discord の声も字幕に出ません。

## ライブ設定（配信中にその場で変える） { #live }

本体の **運用 → ライブ設定** に、このプラグインの「配信ごとに変わる値」が並びます。設定画面を開かずに値を入れて **「反映」** を押せば、すぐプラグインに入ります。しくみは [標準設定項目 - ライブ設定とプラグインの帯](../startup/startup_basic.md#live-settings) をご覧ください。

| 項目 | 説明 |
|:--|:--|
| 「保存されているトークンを消す」ボタン | BOT を替えるときや、保存されている値を読めなくなったときに使います。 |
| チャンネル ID | 字幕を出すチャンネルです。Discord で「ID をコピー」した値を貼ります。 |
| 話した内容を Discord へ送る | 設定画面の同じ名前のスイッチです |
| Discord の発言を受け取る | 設定画面の同じ名前のスイッチです |

**「接続」／「切断」** ボタンで BOT の接続を切り替えます。画面上部のプラグインの帯で、このプラグインのアイコンを**ダブルクリック**しても同じように切り替えられます（1 回のクリックはこれまでどおり設定を開きます）。

* 自分で切断したときは、自動ではつなぎ直しません。「接続」で戻ります
* 切断している間は、字幕も読み上げの音も Discord へ送りません


## 基本設定の手順

### ステップ1：プラグインを有効にする

<div class="step-guide">
  <div class="step-item">
    <h3>プラグイン一覧からDiscord BOTを有効化</h3>
    <p>上のタブ <strong>プラグイン</strong> → <strong>プラグインを追加</strong> で Discord 連携を選んで <strong>追加する</strong> を押します（<a href="../enabled/">プラグインの有効化</a>）</p>
    <div class="annotated-image">
      <img src="../images/plugin_enabled_add.png" alt="プラグインを追加">
    </div>
  </div>
</div>

### ステップ2：Discord BOTを作成する

<div class="step-guide">
  <div class="step-item">
    <h3>Discord開発者ポータルにアクセス</h3>
    <p><a href="https://discord.com/developers/applications" target="_blank">Discord開発者ポータル</a>を開き、アカウントでログインします</p>
    <div class="annotated-image">
      <img src="../../cs/images/cs_colab_discord_p9.png" alt="Discord開発者ポータル">
      <div class="annotation" style="top: 0%; left: 70%;">
        「New Application」をクリック
      </div>
    </div>
  </div>
  
  <div class="step-item">
    <h3>アプリケーション名を設定</h3>
    <p>BOTの名前を入力します（例：「ゆかコネ連携BOT」など）</p>
    <div class="annotated-image">
      <img src="../../cs/images/cs_colab_discord_p10.png" alt="アプリケーション名設定">
      <div class="annotation" style="top: 40%; left: 60%;">
        わかりやすい名前を入力
      </div>
    </div>
  </div>
  
  <div class="step-item">
    <h3>BOTの設定を行う</h3>
    <p>左メニューから「Bot」を選択し、BOTを作成します</p>
    <ol>
      <li>左側のメニューから「Bot」をクリック</li>
      <li>「Add Bot」ボタンをクリック</li>
      <li>確認ダイアログが表示されたら「Yes, do it!」をクリック</li>
    </ol>
  </div>
  
  <div class="step-item">
    <h3>重要：メッセージ閲覧権限を有効にする</h3>
    <p>BOTがメッセージを読めるように設定します（必須）</p>
    <div class="annotated-image">
      <img src="../images/plugin_discord_p3.png" alt="Intents設定">
      <div class="annotation" style="top: 10%; left: 50%;">
        「Message Content Intent」をONにする（重要）
      </div>
    </div>
    <div class="tips-box">
      <h4>注意</h4>
      <p>この設定を忘れると、BOTがDiscordのメッセージを読み取れず、連携機能が動作しません！</p>
    </div>
  </div>
</div>

### ステップ3：接続情報を取得する

<div class="step-guide">
  <div class="step-item">
    <h3>Client IDを取得</h3>
    <p>左メニューの「General Information」から「Application ID」をコピーします</p>
    <div class="annotated-image">
      <img src="../../cs/images/cs_colab_discord_p11-4.png" alt="Client ID取得">
      <div class="annotation" style="top: 30%; left: 60%;">
        この「Application ID」をコピー
      </div>
    </div>
  </div>
  
  <div class="step-item">
    <h3>トークンを取得</h3>
    <p>「Bot」ページで「Reset Token」をクリックし、トークンを表示してコピーします</p>
    <div class="annotated-image">
      <img src="../../cs/images/cs_colab_discord_p11.png" alt="トークン取得">
      <div class="annotation" style="top: 30%; left: 60%;">
        「Reset Token」→トークンをコピー
      </div>
    </div>
    <div class="tips-box">
      <h4>トークンの取り扱いに注意</h4>
      <p>トークンは他人に知られると、あなたのBOTを操作される恐れがあります。安全に管理してください。</p>
    </div>
  </div>
  
  <div class="step-item">
    <h3>チャンネルIDを取得</h3>
    <p>Discordアプリでチャンネル名を右クリックし「IDをコピー」を選択</p>
    <div class="annotated-image">
      <img src="../../cs/images/cs_colab_discord_p13.png" alt="チャンネルID取得">
      <div class="annotation" style="top: 40%; left: 60%;">
        テキストチャンネルを右クリック→「IDをコピー」
      </div>
    </div>
    <div class="tips-box">
      <h4>IDが見つからない場合</h4>
      <p>IDをコピーするオプションが表示されない場合は、Discordの設定で「開発者モード」をオンにしてください。（設定→詳細設定→開発者モード）</p>
    </div>
  </div>
</div>

### ステップ4：プラグインに情報を設定

<div class="step-guide">
  <div class="step-item">
    <h3>プラグイン設定画面を開く</h3>
    <p>Discord BOTプラグインの「設定」ボタンをクリックします</p>
    <div class="annotated-image">
      <img src="../images/v30/discord_1.png" alt="プラグイン設定画面">
    </div>
  </div>
  
  <div class="step-item">
    <h3>接続情報を入力</h3>
    <p>先ほど取得した3つの情報を入力します</p>
    <table>
      <tr>
        <th>設定項目</th>
        <th>入力する内容</th>
      </tr>
      <tr>
        <td>クライアント ID</td>
        <td>コピーしたApplication ID</td>
      </tr>
      <tr>
        <td>トークン</td>
        <td>コピーしたBOTトークン</td>
      </tr>
      <tr>
        <td>チャンネル ID</td>
        <td>コピーしたチャンネルID</td>
      </tr>
    </table>
  </div>
  
  <div class="step-item">
    <h3>接続する</h3>
    <p>設定の <strong>接続</strong> のページの <strong>接続</strong> ボタンを押して、BOTとつながることを確かめます</p>
    <div class="annotated-image">
      <img src="../images/v30/discord_1.png" alt="接続">
    </div>
    <div class="tips-box">
      <h4>接続に失敗する場合</h4>
      <ul>
        <li>入力情報（クライアント ID、トークン、チャンネル ID）が正しいか確認</li>
        <li>BOTの「Message Content Intent」がONになっているか確認</li>
        <li>インターネット接続に問題がないか確認</li>
      </ul>
    </div>
  </div>
</div>

### ステップ5：転送設定を行う

<div class="step-guide">
  <div class="step-item">
    <h3>転送方向を選択</h3>
    <p>設定の <strong>送受信</strong> のページで、どの方向でデータをやり取りするか設定します</p>
    <ul>
      <li><strong>Discord の発言を受け取る</strong>：Discordのメッセージをゆかコネに取り込む</li>
      <li><strong>話した内容を Discord へ送る</strong>：ゆかコネの音声認識結果をDiscordに送信する</li>
    </ul>
    <div class="tips-box">
      <h4>使い方に合わせて選択</h4>
      <p>両方向を有効にすると、音声認識した内容がDiscordに送信され、その返信も取り込めます。コラボ配信などで便利です。</p>
    </div>
  </div>
  
  <div class="step-item">
    <h3>追加オプションを設定</h3>
    <p>必要に応じて追加設定を行います</p>
    <ul>
      <li><strong>話した人の名前で分けて字幕に出す</strong>：コラボ配信など複数人のやり取りではONにする</li>
      <li><strong>BOT の発言も受け取る</strong>：BOTの投稿も受信したい場合はONにする</li>
      <li><strong>この名前を含む人だけ受け取る</strong>：特定の名前の人の発言だけ取り込みたい場合に設定（1 行に 1 つ）</li>
    </ul>
  </div>
</div>

### ステップ6：BOTをDiscordサーバーに招待

<div class="step-guide">
  <div class="step-item">
    <h3>招待URLを生成</h3>
    <p>Discord開発者ポータルの「OAuth2」→「URL Generator」で招待URLを作成</p>
    <ol>
      <li>左メニューから「OAuth2」→「URL Generator」を選択</li>
      <li>「SCOPES」で「bot」にチェック</li>
      <li>「BOT PERMISSIONS」で必要な権限（最低限「Send Messages」と「Read Message History」）にチェック</li>
      <li>生成されたURLをコピー</li>
    </ol>
  </div>
  
  <div class="step-item">
    <h3>BOTをサーバーに追加</h3>
    <p>コピーしたURLをブラウザで開き、BOTを追加したいサーバーを選択</p>
    <div class="annotated-image">
      <img src="../images/plugin_discord_p4.png" alt="BOT権限設定">
      <div class="annotation" style="top: 40%; left: 60%;">
        必要な権限を選択
      </div>
    </div>
    <div class="tips-box">
      <h4>最小限の権限設定</h4>
      <p>セキュリティのため、BOTに必要最小限の権限だけを与えることをおすすめします。基本は「メッセージの送信」と「メッセージ履歴の閲覧」だけで十分です。</p>
    </div>
  </div>
</div>

## 具体的な使い方

設定が完了したら、以下のような使い方ができます：

<div class="purpose-grid">
  <a href="../../cs/cs_colab_discord/" class="purpose-card">
    <div class="purpose-icon">🎮</div>
    <h3>Discord経由でコラボ配信</h3>
    <p>配信者同士の音声を字幕共有</p>
  </a>
  <a class="purpose-card">
    <div class="purpose-icon">🌐</div>
    <h3>国際交流</h3>
    <p>翻訳字幕をDiscordに送信して多言語コミュニケーション</p>
  </a>
  <a class="purpose-card">
    <div class="purpose-icon">📝</div>
    <h3>議事録作成</h3>
    <p>会議の内容を自動的にDiscordに記録</p>
  </a>
</div>

より詳しい使い方は、[Discord経由でコラボする方法](../cs/cs_colab_discord.md)を参考にしてください。

## 特殊な使い方：読み上げ音声をDiscordに流す

ゆかコネの読み上げ機能と組み合わせて、音声をDiscordのボイスチャンネルに流すことができます。

<div class="step-guide">
  <div class="step-item">
    <h3>前提条件を確認</h3>
    <p>以下の条件をすべて満たす必要があります</p>
    <ul>
      <li>読み上げプラグインが有効になっている</li>
      <li>読み上げプラグインで読み上げる設定になっている</li>
      <li>Discord側でボイスチャンネルを用意している</li>
      <li>BOTに音声チャンネルへの参加権限を付与している</li>
    </ul>
  </div>
  
  <div class="step-item">
    <h3>設定を有効にする</h3>
    <p>Discord 連携プラグインの設定の <strong>音声</strong> のページで「読み上げプラグインの音を Discord へ送る」にチェックを入れます</p>
    <div class="tips-box">
      <h4>使用許諾について</h4>
      <p>一部の音声合成エンジンでは、この使い方が禁止されている場合があります。使用する音声エンジンの利用規約を必ず確認してください。</p>
    </div>
  </div>
  
  <div class="step-item">
    <h3>動作確認をする</h3>
    <p>ゆかコネで音声認識し、読み上げが行われるとDiscordのボイスチャンネルにも音声が流れます</p>
    <div class="tips-box">
      <h4>対応していないエンジン</h4>
      <p>音声ファイルを生成できるエンジンのみ対応しています。CeVIO CS/AI、A.I.Voiceなど一部のエンジンでは機能しない場合があります。</p>
    </div>
  </div>
</div>

## トラブルシューティング

<div class="tips-box">
  <h4>BOTがメッセージを取得できない</h4>
  <ul>
    <li>Discord開発者ポータルのBot設定で「Message Content Intent」がONになっているか確認</li>
    <li>BOTがチャンネルのメッセージを読む権限を持っているか確認</li>
    <li>チャンネルIDが正しいか確認（カテゴリではなく個別のチャンネルIDが必要）</li>
  </ul>
</div>

<div class="tips-box">
  <h4>「接続」でエラーが出る</h4>
  <ul>
    <li>クライアント IDとトークンが正しいか確認</li>
    <li>インターネット接続に問題がないか確認</li>
    <li>トークンが再生成された場合は新しいトークンを設定</li>
  </ul>
</div>

<div class="tips-box">
  <h4>BOTがDiscordサーバーに表示されない</h4>
  <ul>
    <li>招待URLのパーミッション設定を確認</li>
    <li>開発者ポータルでBOTが作成されているか確認</li>
    <li>BOTを正しいサーバーに招待したか確認</li>
  </ul>
</div>
