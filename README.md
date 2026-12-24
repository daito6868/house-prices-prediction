# House Prices - 住宅価格予測

## 概要
KaggleのHouse Pricesコンペティションに取り組みました。
機械学習の理解を深めることを目的として、欠損値処理、
カテゴリ変数の処理、特徴量エンジニアリングによる
予測精度の変化を検証しました。

## 使用技術
- Python
- pandas
- NumPy
- scikit-learn
- LightGBM
- Google Colab

## 分析内容

| ファイル | 内容 |
|---|---|
| [01_baseline](01_baseline.ipynb) | ベースラインの作成 |
| [02_missing_onehot](02_missing_onehot.ipynb) | One-Hot Encodingの検証 |
| [03_missing_label](03_missing_label.ipynb) | Ordinal Encodingの検証 |
| [04_feature_engineering](04_feature_engineering.ipynb) | 10個の特徴量を個別に検証し、初回の3個と追加の7個をグループ別に比較 |

## 評価方法
- 5分割交差検証（KFold）
- 目的変数を対数変換した後のRMSE
- random_state = 42

## 実験結果

| 実験内容 | CV RMSE |
|---|---:|
| ベースライン | 0.13395 |
| One-Hot Encoding（欠損補完なし） | 0.13439 |
| Ordinal Encoding（カテゴリ欠損補完あり） | 0.13576 |
| 初回の3特徴量をまとめて追加 | 0.13515 |
| 追加検証の7特徴量をまとめて追加 | 0.13462 |

※ RMSEは小さいほど予測精度が高い。

## 特徴量を追加した結果

5分割交差検証では、**特徴量を追加しないベースラインの平均RMSEが最小（0.133952）**でした。

初回は住宅の品質と建築年を組み合わせた指標など、3個の特徴量を作成しました。

追加検証では、決定木が1回の分岐で住宅の広さや築年数を判定できるように、総床面積や売却時の築年数など7個を作成しました。

追加検証では初回の3個を除き、同じベースラインと比較しました。

### 1個ずつ追加した場合

| 追加した特徴量 | CV RMSE |
|---|---:|
| `OQ+YB` | 0.135609 |
| `GA+1st+2nd` | 0.135606 |
| `A/C` | 0.134552 |
| `HouseAge` | 0.134530 |
| `RemodelAge` | 0.135611 |
| `TotalSF` | 0.134413 |
| `QualityArea` | 0.137589 |
| `TotalBath` | 0.135897 |
| `BsmtFinRatio` | 0.134396 |
| `OutdoorArea` | 0.134040 |

### 考察

10個のうち最もベースラインに近かったのは、敷地面積から1階の床面積を引いた `OutdoorArea` でした。
RMSEの差は約0.000088で、今回の分割では改善を確認できませんでした。

既存の特徴量で同様の情報を捉えられていた可能性があります。
例えば、築年数の計算に使った建築年と売却年は、どちらも元のデータに含まれています。

今後は既存の特徴量との関係を調べ、分割を変えても結果が安定するか検証します。

## 実行環境
Google Colabを使用しています。
実行する際は、データセットをダウンロードし、
Google Drive内のファイルパスを変更してください。

## データセット
[Kaggle - House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)
