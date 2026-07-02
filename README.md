# Amazon Hisse Fiyatı Tahmini - LSTM ve GRU ile

## Proje Hakkında
Bu projede Amazon'un (AMZN) 2006-2018 yılları arasındaki günlük kapanış fiyatları,
PyTorch kullanılarak LSTM ve GRU modelleriyle tahmin edilmiştir.

## Kullanılan Teknolojiler
- Python 3
- PyTorch
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Veri Seti
Kaggle'dan alınan Amazon hisse fiyatı verisi (2006-2018).
3019 günlük kapanış fiyatı içermektedir.

## Yöntem
- 20 günlük sliding window yöntemi
- %80 train / %20 test split
- MinMaxScaler ile normalizasyon (-1, 1)

## Sonuçlar
| Model | Test RMSE |
|-------|-----------|
| LSTM  | 236.34 $  |
| GRU   | 50.77 $   |

**Kazanan: GRU** 🏆

GRU modeli LSTM'e kıyasla çok daha düşük hata ile tahmin yaptı.
