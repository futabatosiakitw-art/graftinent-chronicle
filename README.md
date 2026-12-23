# Graftinent — 明かされた真実

冒険者が明らかにした公開情報だけを収録する静的な記録庫。

## 更新の順序
1. Discordの「明かされた真実」で公開する事実・発見を確定する。
2. その内容だけを chronicle.json の records に追加する。
3. オリジナルの地図、街のイラスト、図鑑素材がある場合は images/ に追加し、record.image と record.alt を設定する。
4. 公開ページと画像が表示されることを確認する。

category は world / places / characters / creatures / skills / history。id は一意で、title・body は必須。label、date、tags、image、alt は任意。
未発見スキル、習得条件、GM用計算式、キャラクター保存データ、Discordの非公開ログやID、秘密鍵は一切このリポジトリに置かない。

## 人物図鑑
章のクリア後、Discordで明かされた人物の名前・経歴・冒険の記録など、公開用のキャラクター情報だけを characters に登録する。プレイヤー本人の名前、Discord ID、非公開の設定、キャラクターシートは掲載しない。本人がキャラクターの放棄を確定した場合は操作枠から外し、世界に残るNPCとして同じ人物記録を更新する。人物を重複登録しない。
