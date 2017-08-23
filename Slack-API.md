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

## レスポンス例
### slackAPI.prototype.getChannel
```
{ id: 'C32NML563',
  name: 'general',
  is_channel: true,
  created: 1479103330,
  creator: 'U32NA2MFY',
  is_archived: false,
  is_general: true,
  unlinked: 0,
  name_normalized: 'general',
  is_shared: false,
  is_org_shared: false,
  has_pins: true,
  is_member: true,
  is_private: false,
  is_mpim: false,
  last_read: '1503412069.000053',
  members: [ 'U31S76SGZ', 'U32K9P477', 'U32L3LKQD', 'U32NA2MFY', 'U32R0FPS8' ],
  topic:
   { value: 'Company-wide announcements and work-based matters',
     creator: '',
     last_set: 0 },
  purpose:
   { value: 'This channel is for team-wide communication and announcements. All team members are in this channel.',
     creator: '',
     last_set: 0 },
  previous_names: [] }
```
```
{ id: 'C32NML5UP',
  name: 'random',
  is_channel: true,
  created: 1479103330,
  creator: 'U32NA2MFY',
  is_archived: false,
  is_general: false,
  unlinked: 0,
  name_normalized: 'random',
  is_shared: false,
  is_org_shared: false,
  has_pins: true,
  is_member: true,
  is_private: false,
  is_mpim: false,
  last_read: '1502475914.622825',
  members: [ 'U31S76SGZ', 'U32K9P477', 'U32L3LKQD', 'U32NA2MFY', 'U32R0FPS8' ],
  topic:
   { value: 'Non-work banter and water cooler conversation',
     creator: '',
     last_set: 0 },
  purpose:
   { value: 'A place for non-work-related flimflam, faffing, hodge-podge or jibber-jabber you\'d prefer to keep out of more focused work-related channels.',
     creator: '',
     last_set: 0 },
  previous_names: [] }
```

### メッセージ
```
{
 "reply_to": 17064,
 "type": "message",
 "channel": "C58KA84LD",
 "user": "U32NA2MFY",
 "text": "わあああ！",
 "ts": "1503469125.000216"
}
```
