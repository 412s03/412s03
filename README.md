# 新島 壮 ｜ Soh Niijima

ロケバスの運転手として、一日の仕事を終えた後の報告を楽にしたくて、勤怠管理システムを作りました。使う人の「ここが面倒」を聞き、毎日の手間を少しずつ減らせる開発職を目指しています。

[ポートフォリオを見る](https://soh-niijima-portfolio.netlify.app/)　・　[勤怠管理の事例を見る](https://soh-niijima-portfolio.netlify.app/#case)

## 制作したもの

| 作品 | 自分が考えたこと | 実装の見どころ |
| --- | --- | --- |
| ロケバス会社の勤怠管理 | 乗務後の時刻入力と社長の集計を一度の記録で済ませたい | 出発・帰着時刻の自動入力、役割ごとの画面、旧システムとの集計結果の照合 |
| [モルパ！](https://molkky-pocket-rally.lovable.app/) | 砂に書いていた2チームの点数を、誰でも管理できるようにしたい | 得点・手番・イベントを一緒に戻せる取り消し処理 |
| [えきルーレット東京](https://github.com/412s03/eki-roulette) | 行き先は偶然に任せても、移動時間は選べるようにしたい | 駅と路線の組を使い、乗り換えや徒歩を含む所要時間を計算 |
| [おあいこ](https://oaiko.netlify.app/) | 交互に払ったときの差を一目で把握したい | 精算済みの記録を除外し、残りの差額を手描きのキャラクターが乗るシーソーで表現 |

## コードで見る制作の工夫

- **[molpa-engine](https://github.com/412s03/molpa-engine)**　投球前の状態を残しておき、取り消すときの再抽選を防いでいます。TypeScriptの得点処理とVitestのテスト128件をまとめました。
- **[eki-roulette](https://github.com/412s03/eki-roulette)**　経路計算を画面から切り離し、架空の路線で環状線や乗り換えをテストできるようにしました。
- **[app-logic](https://github.com/412s03/app-logic)**　立て替え精算、8人28組の集計、相互投票の判定を、架空のデータだけで試せる形にまとめました。
- **[soh-portfolio](https://github.com/412s03/soh-portfolio)**　社員と社長の画面を切り替え、報告から集計までを架空データで体験できるデモを作りました。

## 開発の進め方

手順を書き出して、人が判断する場面と自動化できる作業を分けます。AIを活用しながら試作し、日付をまたぐ勤務や、入力を取り消してやり直す場面も確認します。業務システムのデモは架空のデータで動きます。

- 制作で使用　HTML / CSS / JavaScript / TypeScript / Google Apps Script / Google スプレッドシート / Figma / Studio
- 学習中　Java / AWS
