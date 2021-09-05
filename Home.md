# WebSocketで送信するメッセージ作成の流れ

* `parsers.build_event_texts_from_iid_or_grpid(iid, game, grpid=None)`
  * `parsers.build_card_event_texts(card, game)`
    * `parsers.build_event_text(text, event_type, hover_text=None)`

`parsers.build_event_texts_from_iid_or_grpid`を呼び出す関数は以下。

* `parsers.parse_mulligan_req_message(message, timestamp=None)`
* `parsers.parse_game_state_message(message, timestamp=None)`