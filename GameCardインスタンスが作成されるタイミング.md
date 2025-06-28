* parsers.py
  * player.put_instance_id_in_zone(instance_id, owner, zone, message['zones'])
  * zone.match_game_id_to_card(instance_id, card_id)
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