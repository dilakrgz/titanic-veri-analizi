# Titanic Veri Analizi

Titanic yolcu verisi (891 satır, 12 sütun) üzerinde veri temizleme, keşifsel analiz ve hayatta kalma tahmini çalışması.

## Yapılanlar
- Eksik veri analizi (Age: 177, Cabin: 687, Embarked: 2)
- İsimlerden unvan çıkarma ve unvanları gruplama
- Eksik yaşları unvan ortalamalarıyla doldurma
- Cabin sütununu çıkarma, eksik biniş limanlarını tamamlama
- Kategorik değişken dönüşümü ve yaş ölçekleme
- Random Forest ile sınıflandırma

## Sonuçlar (test verisi, %20)
| Metrik | Değer |
|---|---|
| Accuracy | 0.82 |
| F1 | 0.75 |
| ROC AUC | 0.84 |

## Kullanılan Araçlar
Python, pandas, NumPy, seaborn, missingno, scikit-learn

## Veri Seti
[Kaggle Titanic](https://www.kaggle.com/c/titanic)
