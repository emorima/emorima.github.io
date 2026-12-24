---
layout: post
title:  "StackChanを買いました"
date:   2026-12-25 00:00:00 +0900
tags: [stackchan]
---
この記事は、[ケーシーエスキャロットキャロット AdventCalendar 2026](https://qiita.com/advent-calendar/2026/kcscarrot) の14日目に投稿する予定だった記事です。

仕事の予定と自分の体力を読み間違えて、記事を書く予定だった週末は、休日出勤と体力回復で消えていました。

先週で年内の仕事が一段落したので、やっと遊べる!!!

![StackChan](/assets/images/20261225/stackchan.png){:style="width:100%"}

かわいい

StackChanは、M5Stack とユーザーコミュニティーが一緒に作ったAI連携可能なデスクトップロボットです。
私は、[SWITCH SCIENCE](https://www.switch-science.com/products/11129) で購入しました。

実は、9月に Rails Girls Tokyo, More! の時に開封していたのですが、
10月あたりからの忙しさもあって、そのままとなってしまっていました。

StackChan を使うにあたり、最初にやりたかったことは、使うAIの変更でした。

出荷時の firmware では、AI Agent 機能を使うと、音声や画像がすべて中国のサーバーに送られてしまうので、
まずはここから。

## どうやるかを調べる

SD カードに `config.json` を置いて接続先を変える方法を見つけたのですが、
[公式の firmware](https://github.com/m5stack/StackChan/tree/main/firmware) をもとに別の人が作った派生版の機能だったため、
まずは、公式の firmware の中身を見てみることに。

公式の firmware は [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) をベースにしていて、
こんな流れでサーバーとつながっていました。

1. 起動すると、ビルド時に設定した `CONFIG_OTA_URL` に問い合わせる
2. その返事に書いてある WebSocket の URL に接続する
3. WebSocket で音声（Opus）をやりとりして会話する

ということは、`CONFIG_OTA_URL` を自分のサーバーに向けてビルドし直せば、
その先は自分で好きな AI につなげられるはず！

こういう構成にしました。

```
StackChan ──音声(Opus)──▶ 自作サーバー(Ruby) ──▶ OpenAI 音声認識
    ▲                        │               ──▶ ChatGPT（StackChan のカメラなども呼べる）
    └────音声(Opus)───────── ┘               ──▶ 音声合成（OpenAI か VOICEVOX）
```

## AI と一緒に実装する

サーバーは、Claude Code と一緒に Ruby で書きました。
gem は使わず、Ruby の標準ライブラリだけで動きます。
音声の変換に使う libopus だけは、Fiddle で直接呼び出しています。

| ファイル | 役割 |
|---|---|
| `server.rb` | HTTP / WebSocket の受付、起動時の問い合わせ(OTA) の返事、写真の受け取り |
| `lib/session.rb` | 1台ぶんの会話の処理 |
| `lib/vad.rb` | 音量で話し始め・話し終わりを判定 |
| `lib/mcp_bridge.rb` | StackChan の機能（カメラなど）の一覧取得と実行 |
| `lib/ai_client.rb` | OpenAI（音声認識・ChatGPT・画像の説明・音声合成）と VOICEVOX |
| `lib/opus.rb` | libopus の呼び出し |
| `lib/mini_websocket.rb` | WebSocket の最小実装 |

使っているモデルは、こんな感じです。

- 音声認識: `gpt-transcribe`
- 返事を作る: `gpt-6-luna`
- 音声合成: `gpt-4o-mini-tts`（声は coral）

firmware は、公式の [m5stack/StackChan](https://github.com/m5stack/StackChan) をフォークして、
接続先だけ変えてビルドしています。
ビルドには ESP-IDF v6.1 が必要です。

ESP-IDF の環境は、[mruby Girls](https://mrubygirls.github.io/guides/esp32/wsl_setup) で作っていたので、
tag を切り替えて、submodule を更新しただけでした（ESP-IDF は `~/esp/esp-idf` にあります）。

作業用に `~/stackchan` というディレクトリを作り、firmware とサーバーをその中に置いています。

```
~/stackchan/
├── StackChan/          # firmware（m5stack/StackChan をフォークしたもの）
└── stackchan-server/   # 自作の Ruby サーバー
```

firmware のビルドと書き込みは、こんな手順です。

```sh
cd ~/stackchan
git clone https://github.com/m5stack/StackChan.git
cd StackChan/firmware
python3 ./fetch_repos.py    # 必要なライブラリを取ってくる

. ~/esp/esp-idf/export.sh   # ESP-IDF の環境を読み込む

# 接続先を自分の PC にする
echo 'CONFIG_OTA_URL="http://<PCのIPアドレス>:8765/ota/"' > sdkconfig.defaults.local
rm -f sdkconfig             # 古い設定が残らないように消しておく

idf.py build
idf.py -p /dev/ttyACM0 flash monitor   # USB でつないだ StackChan に書き込む
```

サーバーは、OpenAI の API キーを環境変数 `OPENAI_API_KEY` に設定して、起動するだけです。
（サーバーのコードはまだ公開していません。後で公開します）

```sh
cd ~/stackchan/stackchan-server
ruby server.rb
```

## つまずいたこと

一発で動いたわけではなく、いろいろつまずきました。

### ESP-IDF の環境が読み込めない

`. ./export.sh` と打つべきところを `./export.sh` と打っていて、「許可がありません」と怒られていました。
ドットとスペース、大事。

### OpenAI のクレジットが足りない

`429 insufficient_quota` が返ってきて、何かと思ったら、無料でAPI作っただけで進めていたため、クレジット不足でした。
Billing でクレジットを追加して解決。 💰

### 返事が遅い（約20秒）

最初は、話しかけてから返事が返ってくるまで20秒くらいかかっていました。

調べてみると、StackChan は会話中、こちらが黙っている間も音声を送り続けていて、
サーバー側は15秒の上限まで話し終わりを待っていたのが原因でした。

そこで、

- 音量で「話し終わった」ことを判定する
- ChatGPT の返事を全部待たずに、1文できたらすぐ音声にして送る

ようにしたところ、3〜4秒くらいで返事が返ってくるようになりました。

### 2回目以降に反応しない

1回目は返事をしてくれるのに、2回目からは無視されるように。
StackChan が話し終わった直後に届く「聞き始めます」の合図を、サーバーが無視していたのが原因でした。

### 声がとぎれる

StackChan の声がぶつぶつとぎれていました。
再生より先に送っておく音声の量を 0.12 秒から 0.48 秒に増やしたら、なめらかになりました。

### ネットワークを変えたら接続できない

自宅の Wi-Fi からスマホのテザリングに切り替えたら、`Connection timed out` でつながらなくなりました。
PC の IP アドレスが変わったからで、新しい IP アドレスで firmware をビルドし直して解決。

接続先をビルド時に埋め込んでいるので、ネットワークが変わるたびにビルドし直す必要が...

### 写真を撮ってくれなくなった

公式のクラウドにつないでいたときは、「何が見える？」と聞くとカメラで写真を撮ってくれていたのに、
自作サーバーにしたら撮ってくれなくなりました。

StackChan は、自分ができること（カメラなど）を MCP でサーバーに伝えているのですが、
サーバーがそれを無視していたのが原因でした。

今は、こんな流れで写真を撮れるようにしています。

1. サーバーが StackChan に、写真の送り先を教える
2. StackChan が、自分の機能の一覧（`self.camera.take_photo` など）を返す
3. ChatGPT が必要なときに、カメラの機能を呼ぶ
4. StackChan が写真を撮ってサーバーに送る
5. サーバーが写真の内容を説明して、それを ChatGPT に渡す

…と書きましたが、実はこのカメラ対応版は、まだ実機で確認できていません。

## これからやりたいこと

- カメラ対応版を実機で確認する
- 音声合成を VOICEVOX に切り替える（`gpt-4o-mini-tts` が 2027年1月6日に終了予定なので、それまでに）
- ネットワークが変わるたびにビルドし直さなくていいようにする
- 会話ログやキャラ設定を編集できる管理画面を Rails で作る

## おわりに

9月に開封したきりとなっていた StackChan が、やっと ChatGPT と会話できるようになりました。

かわいいだけじゃなくて、ちゃんとおしゃべりしてくれて、
いろんなことができる StackChan に育てていきたいと思います。
