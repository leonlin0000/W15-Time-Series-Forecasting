# Time Series Forecasting
## 傳統時間序列模型與遞迴神經網路之比較

**Machine Learning | Python | SARIMA | LSTM | Data Analysis**

---

## 1. Project Overview｜專案介紹

本專案透過 Python 進行時間序列分析，比較傳統統計模型 SARIMA 與深度學習模型 LSTM 在大氣 CO₂ 濃度預測上的表現。

本研究的核心問題是：

**深度學習是否一定比傳統統計模型具有更好的預測能力？**

透過相同資料集及相同測試期間，建立不同預測模型，並使用多種評估指標比較其準確度。

## 2. Dataset｜資料集介紹

本研究使用 statsmodels 內建的 Mauna Loa 大氣 CO₂ 濃度資料。

| 項目 | 內容 |
|---|---|
| 資料來源 | statsmodels.datasets.co2 |
| 觀測地點 | Mauna Loa, Hawaii |
| 資料期間 | 1958–2001 |
| 資料頻率 | 每月平均 |
| 資料筆數 | 526 筆 |
| 測試期間 | 最後 60 個月 |
| 分析單位 | ppm |

原始資料為每週觀測值，經過月平均處理及線性內插補足缺失值。

## 3. Methodology｜分析方法

本專案主要分為以下四個分析階段：

### 3.1 Exploratory Data Analysis
- 時間序列資料觀察
- 趨勢與季節性分析
- STL 時間序列分解

### 3.2 Stationarity Testing
- ACF / PACF 自相關分析
- ADF 定態檢定
- KPSS 定態檢定
- 一般差分與季節差分

### 3.3 Forecasting Models
- Naive Forecast
- Seasonal Naive Forecast
- Drift Forecast
- SARIMA
- LSTM

### 3.4 Model Evaluation
使用以下指標評估模型：

- RMSE：均方根誤差
- MAE：平均絕對誤差
- MAPE：平均絕對百分比誤差
- MASE：平均絕對比例誤差

## 4. Results｜分析結果

在最後 60 個月的測試期間，各模型的預測表現如下：

| Model | RMSE | MAE | MASE |
|---|---:|---:|---:|
| SARIMA | 0.945 | 0.850 | 0.678 |
| LSTM | 1.731 | 1.558 | 1.244 |
| Drift | 3.208 | 2.698 | 2.154 |
| Seasonal Naive | 5.727 | 5.159 | 4.119 |
| Naive | 6.188 | 5.504 | 4.394 |

### Key Findings｜主要發現

1. SARIMA 在本次測試設定下具有最低的 RMSE，預測表現最佳。
2. SARIMA 的 MASE 為 0.678，代表其平均誤差約為季節天真預測的 67.8%。
3. LSTM 的 RMSE 為 1.731，高於 SARIMA 的 0.945。
4. 深度學習模型不一定在所有時間序列預測問題中都優於傳統統計模型。

## 5. Conclusion｜研究結論

本次分析顯示，在 Mauna Loa CO₂ 濃度資料及最後 60 個月的測試設定下，SARIMA 的預測表現優於 LSTM。

這項結果說明，模型的選擇不應只依賴技術的新穎程度，而應根據資料特性、預測情境及實際評估結果進行判斷。

然而，本研究僅使用單一資料集與單一測試期間，因此不能直接推論 SARIMA 在所有時間序列問題中都優於 LSTM。

## 6. Learning Outcomes｜學習心得

透過本次課程作業，我學習到如何使用 Python 進行資料處理、時間序列分析及預測模型評估。

我也進一步理解 ACF、PACF、ADF、KPSS 等分析工具的用途，以及 SARIMA 和 LSTM 在預測方法上的差異。

這次實作讓我認識到，資料分析不只是執行程式與建立模型，更重要的是理解資料特性、設計公平的比較條件，並根據結果提出合理的解釋。

未來希望將這些技術延伸應用於金融市場、商業趨勢及產業資料分析。

## 7. Tools & Technologies｜使用工具

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- TensorFlow / Keras
- SARIMA
- LSTM

## 8. Project Files｜專案檔案

- Jupyter Notebook：Python 程式與分析過程
- PDF Report：作業報告與執行成果

---

**Project Category:** Machine Learning / Time Series Analysis

**Course:** Machine Learning (DTG0013027)
