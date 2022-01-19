# WebSocketで送信するメッセージ作成の流れ

* `parsers.build_event_texts_from_iid_or_grpid(iid, game, grpid=None)`
  * `parsers.build_card_event_texts(card, game)`
    * `parsers.build_event_text(text, event_type, hover_text=None)`

`parsers.build_event_texts_from_iid_or_grpid`を呼び出す関数は以下。

* `parsers.parse_mulligan_req_message(message, timestamp=None)`
* `parsers.parse_game_state_message(message, timestamp=None)`

# バージョン管理

* 1.0.0
  * 新規作成
* 1.0.1
  * requestsのインポートをやめたりとか色々
* 1.1.0
  * MTGA.exe起動確認テキスト修正とか色々
* 1.2.0
  * ゆかりねっとコネクター Neo対応
