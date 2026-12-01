# Boo Pet

丸い白い頭と、小さな黒い目。Booを約2頭身にした、ほんのりドット絵風のアニメーションペットです。

A softly pixel-styled, chibi Boo companion with a round white head and tiny black eyes.

![Boo animation](assets/boo-animation.gif)

## ファイル

- [スプライトシート PNG](assets/boo-spritesheet.png) — 透過背景のPets v2用アトラス
- [アニメーション GIF](assets/boo-animation.gif) / [MP4](assets/boo-animation.mp4)
- [16方向の視線プレビュー](assets/boo-look.gif)
- [全ポーズ一覧](assets/boo-contact.png)
- [元のBoo参考画像](references/)
- [制作プロンプト](prompts/) — 各状態の生成用仕様。生成時には参考画像とレイアウトガイドも使用しています。
- [画像仕様 JSON](sprite-spec.json)

## 動き

| 行 | 状態 | コマ数 |
| --- | --- | ---: |
| 0 | まばたき・待機 | 6 |
| 1 | 右へ走る | 8 |
| 2 | 左へ走る | 8 |
| 3 | 手を振る | 4 |
| 4 | ジャンプ | 5 |
| 5 | しょんぼり | 8 |
| 6 | 入力を待つ | 6 |
| 7 | 考える・作業中 | 6 |
| 8 | 確認する | 6 |
| 9–10 | 16方向を見回す | 16 |

## スプライト仕様

1536 × 2288 px、8列 × 11行。各セルは192 × 208 pxです。全73ポーズを収録し、未使用セルは透明です。視線の角度は上を0°として時計回りに22.5°ずつ進みます。

画像は提供されたBooの参考画像を基に、OpenAIの画像生成で制作しました。各動作を生成した後に透過処理、フレーム抽出、大きさと位置の調整を行い、Petsのスプライト検証に合格したPNGを収録しています。

![Boo poses](assets/boo-poses.png)
