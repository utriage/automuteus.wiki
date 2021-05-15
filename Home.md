<img src="https://github.com/utriage/automuteus/blob/master/assets/BotProfilePicture.png" width="240" />

ギルド Ultimate Triage で使用しているAmong Us用のDiscord Botです。
https://www.utriage.net

# せつめい

* 実体はよく使われているAmongUsのDiscord自動ミュートbotの[AutoMuteUs](https://github.com/denverquane/automuteus)です
* ドキュメントによると自分でbotをホストするなら古めの2.4.3というバージョンを使え、とのことだったので、masterを2.4.3にしてあります
* [Heroku](https://ut-amongus-bot.herokuapp.com/)の個人アカウントにインストールしてあります。無料枠なので、月1000時間までしか起動できません。
  * Botは起動するとDiscordサーバのGateway API（Websocket API）に接続し、Discord上のメッセージなどを監視し始めます。
  * スリープから復帰した瞬間は、`.au`コマンドが二重に認識されてしまったりすることがあると思いますが、復帰して1～2分したら安定して処理してくれると思います

# スリープしないようにする

* AutoMuteUs Botは起動するとDiscordサーバに自分から接続し、この接続を維持して投稿の検知やミュート・ミュート解除の司令ををやり取りしますが、Herokuサーバ上のBotは **「Webリクエスト」（たとえばブラウザでBotのURLを閲覧する）が30分間ないとスリープしてしまいます**
  * Discord上でのチャットのやり取りなどはBotへのWebリクエストを発生させないので、スリープ防止にはなりません
* つまりゲームをしている間、定期的に[Botの死活監視URL: https://ut-amongus-bot.herokuapp.com/](https://ut-amongus-bot.herokuapp.com/)をクリックすればスリープを防げます

# つかいかた

* 【前提】Discordは、全員ブラウザ版ではなく **アプリ版を使用しましょう。** ブラウザ版は高速でメンバーのMute/Unmuteが行われると他の人の声が聞こえなくなったりします。
* [**このリンク**](https://ut-amongus-bot.herokuapp.com/)をクリックすると、Botがスリープから復帰します。"Auto-Mute Us is up and running."と表示されればOK
* ゲームに参加する誰か一人が、[AmongUsCapture](https://github.com/automuteus/amonguscapture)というゲームの内容を監視するアプリをインストールしてください。
  * たぶん[ここ](https://github.com/automuteus/capture-install/releases/latest/download/CaptureInstaller.bat)からインストールスクリプトをダウンロードして、実行するのが早い
* AmongUsCaptureをインストールしてる一人がホスト（代表者）になります。ホストはAmongUsを起動してゲームを作成し、ロビーに入った状態でAmongUsCaptureを起動してください。
* そしたらDiscordのUTサーバにいって、`#amongus用`というチャンネルを作ってあるので、そこで`.au new`と入力します
  * Botがスリープしたり、無料枠を使い切ってたりしてるかもしれないので、反応しないようならGadaに聞いてください。
* Botが反応してセッションの準備が始まると、DiscordのDMが送られてきて、`aucapture://ut-amongus-bot.herokuapp.com:443`で始まるBot URLが送られてくると思います
* そのBot URLをクリックするとAmongUsCaptureがBotを認識して通信を始めてくれるので、`#amongus用`チャンネルの方で司会してくれると思います
* 以下の画像のようになれば準備完了
  * ゲーム画面＋AmongUsCapture
    * <img src="https://github.com/utriage/automuteus/blob/master/assets/Ready.png" width="860" />
  * チャットチャンネル
    * <img src="https://github.com/utriage/automuteus/blob/master/assets/Ready2.png" width="400" />

# しくみ

* ホストのPC
  * AmongUsゲームアプリ - 普通にゲームを実行
  * AmongUsCapture - ↑のAmongUsゲームアプリを監視、↓のAutoMuteUs Botに「誰が何色か」などを伝達し、「誰をMuteしろ」「Muteを解除しろ」などの司令を送る
* Herokuのサーバ（クラウドのどこかにある）
  * AutoMuteUs Bot - ↑のAmongUsCaptureからの情報を受け取って、現在のゲームセッションで「誰が何色か」などを記憶し、↓のDiscord UTサーバに「ユーザだれそれをMute」「Muteを解除」などのリクエストを送る。それ以外に、↓のDiscord UTサーバ上でのメッセージのやり取りを監視し、`.au new`などのコマンドに反応する
* Discordのサーバ（クラウドのどこかにある）
  * UTサーバ - ↑のAutoMuteUs Botからのリクエストに応じて、ユーザをMuteしたりMute解除したりするほか、メンバーのメッセージのやり取りをAutoMuteUs Botに継続的に送信する

Discordのサーバは1つのBotや連携アプリから過剰な量のリクエストを受け取ると流量制限をすることがある。
AutoMuteUsの公式Botが150ゲーム程度しか同時に開催できないのはそのため。