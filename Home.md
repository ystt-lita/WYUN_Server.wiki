# WYUN Server
Javaで書かれたゲーム用メッセージサーバーです。アプリケーションごとに分離されたロビーと、各ロビーのルーム管理、ルーム内でのクライアント間メッセージングを提供します。

## 使い方
### 前提
実行環境として、java 14以上が必要です。環境に合わせ最新のものをインストールしてください。
### インストール
適当な場所にwyun.jarを配置すればOKです。特にフォルダ構成に指定はありません。
### 実行
サーバーの起動方法は以下のコマンドです。
```terminal
$ java -jar wyun.jar Server
```
ポート8929でTCPソケットが開きます。  
動作確認用にクライアントが用意されています。
```terminal
$ java -jar wyun.jar App
```
localhostのポート8929に自動で接続します。他のデバイス上で動くサーバーに接続することはできません。
## 通信内容
サーバーは受信するメッセージがCRLF`\r\n`で区切られているとassumeします。  
### クライアントからサーバーへの接続
#### サーバー→クライアント
[`connected`](connecting.md#%E6%8E%A5%E7%B6%9A%E7%A2%BA%E7%AB%8B%E5%BE%85%E3%81%A1%E7%8A%B6%E6%85%8B)
#### クライアント→サーバー
プレイヤー名(String)、アプリケーションID(Integer)
### ロビー内
#### サーバー→クライアント
[`joinedLobby`](in_lobby.md#joinedLobby)、[`roomList`](in_lobby.md#roomList)、[`lobbyMember`](in_lobby.md#lobbyMember)、[`leftLobby`](in_lobby.md#leftLobby)、[`exit`](in_lobby.md#exit)、[`error`](in_lobby.md#error)
#### クライアント→サーバー
[`join`](in_lobby.md#join)、[`create`](in_lobby.md#create)、[`roomList`](in_lobby.md#roomList-1)、[`exit`](in_lobby.md#exit-1)
### ルーム内
#### サーバー→クライアント
[`joinedRoom`](in_room.md#joinedRoom)、[`roomMember`](in_room.md#roomMember)、[`roomOption`](in_room.md#roomOption)、[`tell`](in_room.md#tell)、[`leftRoom`](in_room.md#leftRoom)、[`exit`](in_room.md#exit)、[`error`](in_room.md#error)
#### クライアント→サーバー
[`broad`](in_room.md#broad)、[`tell`](in_room.md#tell-1)、[`roomMember`](in_room.md#roomMember)、[`roomOption`](in_room.md#roomOption)、[`leave`](in_room.md#leave)、[`exit`](in_room.md#exit-1)
## 注意事項
このサーバープログラムには通信の保護手段やアクセス制御が特に実装されていません。  
公開インターネットにつながるコンピュータ上で実行した場合に生じるいかなる損害も作者は負うことができません。  
ご理解の上使用してください。
## ライセンス
[GNU GPL v3](LICENSE)
## リンク
* [Document](doument.md)
* [WYUN Library](https://github.com/ystt-lita/WYUN_Library)