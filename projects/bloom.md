[プロフィールに戻る](../README.md)

# Bloom

<img width="480" src="../assets/covers/bloom.png" alt="Bloom">

開発時期　2026.10

近くで過ごした時間に応じて相手のプロフィールが少しずつ開く、JPHACKSでの共同制作。僕は別れた後も相手を見返せる履歴画面に取り組みました。

[履歴画面の状態管理](https://github.com/jphacks/os_2607/blob/main/Bloom/Bloom/Frontend/HistoryProfileModel.swift)では、相手が公開を取り消したときに情報を消す処理を実装しました。画面を離れてから通信結果が届く場合も[Swift Testing](https://github.com/jphacks/os_2607/blob/main/Bloom/BloomUWBTests/HistoryProfileTests.swift)でテストを書きました。 [担当箇所の変更履歴](https://github.com/jphacks/os_2607/commit/5aa4df227d1f3c6d3d42ef27e925b3da1610af6b)

[リポジトリを開く](https://github.com/jphacks/os_2607)
