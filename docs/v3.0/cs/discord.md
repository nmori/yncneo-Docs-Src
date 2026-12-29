# Discord とつなぐ・コラボする

**相手にゆかコネを入れてもらえるか**で、道が分かれます。

<div class="purpose-grid">
  <a href="../cs_colab_discord_voice/" class="purpose-card">
    <div class="purpose-icon">🎧</div>
    <h3>相手は通話に入るだけ</h3>
    <p>相手の声を、話した人ごとの字幕に（お試し版）</p>
  </a>
  <a href="../cs_colab_discord/" class="purpose-card">
    <div class="purpose-icon">🤝</div>
    <h3>相手もゆかコネを使う</h3>
    <p>お互いの字幕を、Discord で受け渡す</p>
  </a>
  <a href="../../plugin/plugin_dicordwebhook/" class="purpose-card">
    <div class="purpose-icon">📤</div>
    <h3>自分の字幕をチャンネルに流す</h3>
    <p>アドレスを 1 つ貼るだけ。Bot は要りません</p>
  </a>
</div>

## Bot と Webhook、どっち？

| | できること | 準備 |
|:--|:--|:--|
| [Discord Webhook連携](../plugin/plugin_dicordwebhook.md) | 字幕を Discord へ**送る**だけ | Webhook の URL を貼る |
| [Discord BOT連携](../plugin/plugin_dicord.md) | 送る・**受け取る**・読み上げの声を流す・通話を字幕にする | 自分の Bot を作る |

送るだけなら Webhook が手軽です。

## Discord を使わないコラボ

* 相手が UDトークを使っている → [UDトーク経由でコラボ](cs_colab_udtalk.md)
* 画面を見せ合う → [画面共有でコラボ](cs_colab_rd.md)
* 字幕を共有コードで渡す → [字幕共有](../plugin/plugin_captionshare.md)
