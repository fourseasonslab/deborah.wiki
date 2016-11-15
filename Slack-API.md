# SlackのAPIについて
SlackのAPIには大きく分けて2種類ある。
* RTM : Real Time Messaging API
 * これはリアルタイムに通信して情報をやり取りするAPI。主にイベントの受信に使う。
 * Event APIも同等の機能を持つが、RTMの方が優秀で、使いやすい。
* API Methods
 * 普通のAPI。急ぎでないもの、リアルタイム性を要しないもの。主に情報の取得・メッセージの送信に使う。

## slackbotapiでAPI Methodsを使う
`reqAPI()`を使う。

* 第一引数 : メソッド名（例: chat.postMessage）
* 第二引数 : 投げるデータ（連想配列）

## ChannelとGroup
* Channel : PublicなChannelを指す。`#general`など。
* Group : PrivateなChannelを指す。GUIでは鍵のマークで表される。
* IM : UserへのDirectMessageのこと。`@nikosai`など。

SlackのAPIは`D012345AB`のようなユニークなIDによってChannelやGroupを識別している。メッセージを送信する際は、APIにJSONでメッセージの詳細を投げるのだが、このとき、channelというプロパティにこのユニークなIDを渡す必要がある。
slackbotapiによってこのIDを取得するには，`getGroup('general')`や`getIM('nikosai')`のようにchannelの種類別に他のメソッドを呼び出さなくてはならない。
なお、これらのメソッドによる戻り値は当該channelの詳細情報を含んだ連想配列である。例のユニークなIDは、この連想配列のidプロパティに入っている。