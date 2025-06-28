* parsers.py
  * gameObjectsキーがメッセージに含まれる場合
    * player.put_instance_id_in_zone(instance_id, owner, zone, message['zones'])
    * zone.match_game_id_to_card(instance_id, card_id)
      * ここでのzoneは、gameObjectsキー内のzoneIdで指定されたzone
* game.py
  * Player.put_instance_id_in_zone(self, instance_id, owner_id, zone, messages_zones=[])
    * card, current_zone = self.get_location_of_instance(instance_id, messages_zones)
      * card
        * instance_idが既にCardインスタンスに紐づけられていればCardインスタンスを返す。
        * instance_idがCardインスタンスに紐づけられていなければNoneを返す。
      * current_zone
        * instance_idがいずれかのZoneに存在すれば、そのZoneインスタンスを返す。
        * instance_idがどのZoneにも存在しなければ、Noneを返す。
    * current_zoneがNone＝新規に発番されたinstance_idならば、unknownであるGameCardインスタンスを作成し、zoneに追加する。
    * current_zoneがNoneでない＝既存のinstance_idであり、かつcurrent_zone != zoneならば、
      * current_zone.transfer_card_to(card, zone)
* set.py
  * Zone.transfer_card_to(card, zone)
    * cardがCardインスタンスでなければ、current_zoneからidがマッチするcardを探す。
    * その後、current_zoneからcardを削除し、zoneにcardを追加する。
  * Zone.match_game_id_to_card(instance_id, card_id)
    * card.game_id == instance_id or instance_id in card.previous_iid ならば
      * card.transform_to(card_id)
* card.py
  * GameCard.transform_to(self, card_id)
    * cardを新しい内容に変更する（インスタンス自体が変わるわけではない）

ここまで見ると分かるが、GameCardインスタンスが作成される場合は常にunknownであるGameCardインスタンスが作成され、<br />
GameCard.transform_to()によって新しい内容に変更されることになる。<br />
対戦相手のカードがunknownのままなのは、GameCard.transform_to()を通っていないか、正しく機能していないかのどちらか。<br />
GameCard.transform_to()を通らない＝ card.game_id == instance_id or instance_id in card.previous_iid が成り立たないということになるが、<br />

※Card.game_idはinstance_idと同じ<br />

### Messageの処理順

1. turnInfo
1. gameInfo
1. annotations
   * AnnotationType_ObjectIdChanged
   * AnnotationType_TargetSpec
   * AnnotationType_ResolutionComplete
1. gameObjects
1. zones
1. GameStateType_Diff ※ライフ管理
1. annotations ※2回目
   * AnnotationType_ZoneTransfer
   * AnnotationType_TokenCreated