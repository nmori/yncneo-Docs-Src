# StreamDeckで操作する { #top }

<!-- version-banner -->
<p class="ver-note" markdown>v3 のページです。v2.3 の方は[こちら](../../v2.3/cs/cs_streamdeck.md)</p>

配信中に、ボタンを 1 つ押すだけでミュートや言語の切り替えができます。

## 登録のしかた

1. 下の表から、やりたいことの URL をコピーする
2. StreamDeck のアプリで **Webサイト** のボタンを置く
3. URL の欄に貼る

![StreamDeck の Webサイト](images/cs_colab_deck_p1.png)
![URL を貼る](images/cs_colab_deck_p2.png)

??? question "押しても動かないとき"
    番号 ``11900`` を、ほかのアプリが使っていると、別の番号に変わります。
    ゆかコネの上のタブ **困ったとき** → **動作チェック** → **詳しい情報** の **HTTP(NEO-API)** の番号に書き換えてください。

## 1.認識のON/OFFを操作する

!!! Notice "動作確認について"
    * うまく設定できていれば、指示を出したときゆかコネNEO上部のマイクの色が変わります。

|音声認識結果|URL|
|:----------|:--|
|受け取る	 |http://127.0.0.1:11900/api/mute-off|
|受け取らない| http://127.0.0.1:11900/api/mute-on|
|押すたびに切り替える| http://127.0.0.1:11900/api/mute-toggle|


## 2.定型文をいれる

!!! Notice "動作確認について"
    * うまく設定できていれば、ボタンを押したときに文字が出ます。

* たとえば、StreamDeckを操作したら「あいうえお」と表示されるようにするには、下記URLを設定します。

|URL|
|:--|
|http://localhost:11900/api/input?text=あいうえお|

## 3.翻訳１～４の翻訳をOFFに

!!! Notice "動作確認について"
    * うまく設定できていれば、ボタンを押したとき、その言語の表示が消えます。

* たとえば、翻訳 1 を消すには、下記URLを設定します。

|URL|
|:--|
|http://localhost:11900/api/setTranslationParam?slot=1&engine=off|

|パラメータ|意味|
|:--|:--|
|slot|翻訳の番号（１～４）|


## 4.翻訳１～４の翻訳設定をする

!!! Notice "動作確認について"
    * うまく設定できていれば、ボタンを押したとき、言語設定を変えられます

* たとえば、StreamDeckを操作したら翻訳１を英語にして、DeepL Pro翻訳にする場合

|URL|
|:--|
|http://localhost:11900/api/setTranslationParam?slot=1&engine=deeplpro&language=en|

|パラメータ|意味|
|:--|:--|
|slot|翻訳の番号（１～４）|
|language|言語名|
|engine|翻訳エンジンの種類|

* 詳しい選択肢は、[API設定](../tech/tech_api_neo.md#api-change-translate-view)を参照してください