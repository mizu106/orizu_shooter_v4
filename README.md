# Bell Blossom Formation Shooter v4

## Run

```bash
python -m pip install pygame
python main.py
```

## Enemy movement patterns

- straight
- sine
- wide sine
- zigzag
- dive and recovery

Each wave randomly combines one movement pattern with one formation: vertical line, V, wedge, diamond, or staggered line.

(2026.12.18)　おりづシューターver4.1
- 自機の当たり判定を小さくし、中心に判定マーカーを表示。
- 敵との接触でLIFEが減った理由を表示し、被弾後の無敵点滅を維持。
- ショットを大きく明るく見やすくし、敵撃破時のエフェクトを追加。
- 序盤の敵の速度と出現頻度を抑え、ウェーブ表示と段階的な難易度上昇を追加。
- 編隊を全滅させたときのボーナスとコンボ表示を追加。
- ゲームオーバー画面のツアー日程と「おいでなんし～」を削除し、最終スコアと自己ベストを表示。自己ベストはブラウザーに保存。
- pygbagのビルド対象から公開用フォルダーなどを除外し、配布データを軽量化。
