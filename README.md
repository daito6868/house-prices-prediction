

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
| [04_feature_engineering](04_feature_engineering.ipynb) | 特徴量の作成・検証・考察 |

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
| 特徴量エンジニアリング | 0.13515 |

※ RMSEは小さいほど予測精度が高い。

## 実行環境
Google Colabを使用しています。
実行する際は、データセットをダウンロードし、
Google Drive内のファイルパスを変更してください。

## データセット
[Kaggle - House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)
