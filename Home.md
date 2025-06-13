# FIN実装に伴い動きが悪くなったので修正中のメモ

game.pyのPlayer.put_instance_id_in_zone()のcurrent_zone.transfer_card_to(card, zone)行でエラーが出るようになった。<br />
これは、current_zoneがset.pyで定義されているPoolインスタンスではなく、ただのdictであるために発生する。<br />
current_zoneはself.get_location_of_instance(instance_id, messages_zones)で取得しており、<br />
instance_idに一致するcardがself.all_zoneに見つからなければ、messages_zoneリストの各dictのobjectInstanceIdsリストから一致するIDを探す。<br />
見つかった場合、IDが見つかったdictをそのままcurrent_zoneとして返す。<br />
この場合、当然current_zoneは単なるdictなので、前述のエラーが発生する。<br />
むしろ何で今まで動いてたんですかね？<br />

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
