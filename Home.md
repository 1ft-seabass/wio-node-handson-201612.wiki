こちらは、Wio Nodeハンズオン2016のトップページです。

参加される方への事前情報などを取りまとめていきます。

# connpass

https://iotlt.connpass.com/event/45392/

----

# 事前準備（持ち込み枠・一般参加者へ）

[※最下部に持ち込み枠の方への追加情報もございます。持ち込み枠の方は合わせてご確認ください。](https://github.com/1ft-seabass/wio-node-handson-201612/wiki#%E6%8C%81%E3%81%A1%E8%BE%BC%E3%81%BF%E6%9E%A0%E3%81%AE%E6%96%B9%E3%81%B8%E3%81%AE%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1)

## 2016/12/3追記

完全に同じではありませんが、当日と似た形でenebularを使ってWio Nodeと連携する流れを記事にして、enebularアドベントカレンダーさせていただきました。

事前にご覧いただけるとより雰囲気が分かりやすいかと思います！

[enebularでデータを取りやすいWio Nodeへのシンプルな取得方法 – 1ft-seabass.jp.MEMO](http://www.1ft-seabass.jp/memo/2016/12/03/enebular-wio-node-simple-flow/)

## ノートPCを用意しましょう

当日はWio Nodeへの給電とenebular(Node-RED)を楽しむためにノートPCを持参ください。WiFiはございます。

![](https://github.com/1ft-seabass/wio-node-handson-201612/blob/master/image_20161125_110313_1.png)

## 事前にWio Nodeをダウンロードしてのアカウントを作成ください

各アプリはこちらです。

* [Wio - Google Play の Android アプリ](https://play.google.com/store/apps/details?id=cc.seeed.iot.ap&hl=ja)
* [Wio Linkを App Store で](https://itunes.apple.com/jp/app/wio-link/id1054893491?mt=8)

Wio Nodeのデバイスとアプリの設定は以下を参考に対応ください。

![](https://github.com/1ft-seabass/wio-node-handson-201612/blob/master/image_20161124_145947_7.jpg)

**注意点としては、GoogleアカウントといったSNSログインをしてしまうと後々のトークン取得がやりづらいので、EmailとPasswordでサインアップしましょう！**

　↓  
登録の手順はこちら  
　↓  
[スマホアプリから操作できて、Groveセンサーと繋げられる小型IoTデバイス「Wio Node」 (2/2)：CodeZine（コードジン）](http://codezine.jp/article/detail/9654?p=2)

## enebularのアカウント登録をしましょう

https://enebular.com/

よりアカウント登録します。GitHubアカウント、Herokuアカウント、Salesforceアカウントで登録できるので登録しましょう。

![](https://github.com/1ft-seabass/wio-node-handson-201612/blob/master/image_20161124_150554_12.jpg)

# 持ち込み枠の方への追加情報

持ち込み枠の方へのご連絡です。

まず、一般参加者の方にはハンズオンの機材は以下を考えています。

* Wio Node x 1
* Groveの入力 x 1（ボタン、光センサーといったGroveを1つ）
* Groveの出力 x 1（LED、LED BarといったGroveを1つ）

このあたりの機材を持参いただくとハンズオン進行に合わせやすい思いますので、どうぞよろしくおねがいします。

~~また、Wio Nodeをすでに楽しまれている方にも、enebular（Node-RED）でのWio Nodeノードの操作 [node-red-contrib-wio-seeed]([WarriorRocker/node-red-contrib-wio-seeed: Wio Link Nodes using Grove modules for Node RED](https://github.com/WarriorRocker/node-red-contrib-wio-seeed)) でのIoT制御が楽しめる流れを作る予定です。~~

ハンズオンの流れを考慮して今回はデフォルトのNode-REDで使えるfunctionノードとhttp requestノードを中心にフローを作ることにしました。またenebularではDiscoveryFlowといって公開されたフローを持ってこれる機能があるので、それを使う予定です。

* 参考資料
    * [enebularでデータを取りやすいWio Nodeへのシンプルな取得方法 – 1ft-seabass.jp.MEMO](http://www.1ft-seabass.jp/memo/2016/12/03/enebular-wio-node-simple-flow/)
    * [Watson IoT PlatformとNode-REDで、Wio Nodeのセンサーデータ取得とデバイスへのデータ出力を体験してみよう (1/6)：CodeZine（コードジン）](http://codezine.jp/article/detail/9624)
    * [Node-REDでWio Node用Nodeがあったので使ってみたメモ – 1ft-seabass.jp.MEMO](http://www.1ft-seabass.jp/memo/2016/07/21/node-red-wio-seeed-first-contact/)

----

# 当日アジェンダ

* enebular（今回用）
    * [https://enebular-uhuru.herokuapp.com/](https://enebular-uhuru.herokuapp.com/)
* ダメだったときフロー
    * [[ダメだったときフロー]]
* スライド
    * https://docs.google.com/presentation/d/1B8rfl2FSF5vmi4lAzJFCwwfAIghmG1EfQX3i1xsAQYA/edit?usp=sharing