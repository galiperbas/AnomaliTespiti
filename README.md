# Anomali Tespiti: Makine Öğrenmesi Tabanlı Ağ Saldırı Tespiti - Karşılaştırmalı Benchmark
## NSL-KDD | UNSW-NB15 | CICIDS-2017

Bu çalışma, ağ trafiğindeki anomalileri gerçek zamanlıya yakın biçimde tespit edebilen bir sistemin **model seçimi** aşamasını içermektedir. Üç standart IDS veri seti üzerinde 7 farklı makine öğrenmesi ve derin öğrenme modeli karşılaştırmalı olarak değerlendirilmiştir.

---

## Veri Setleri

| Veri Seti | Özellik | Saldırı Türü | Kaynak |
|-----------|---------|-------------|--------|
| **NSL-KDD** | 41 | DoS, Probe, R2L, U2R | [Kaggle](https://www.kaggle.com/datasets/hassan06/nslkdd) |
| **UNSW-NB15** | 49 | Fuzzers, Backdoors, DoS, Exploits vb. | [Kaggle](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15) |
| **CICIDS-2017** | 83 | DDoS, Brute Force, Web Attack, Infiltration vb. | [Kaggle](https://www.kaggle.com/datasets/cicdataset/cicids2017) |

## Modeller

| Kategori | Model | Açıklama |
|----------|-------|----------|
| Klasik ML | Random Forest | 200 ağaç, max_depth=20 |
| Klasik ML | XGBoost | 200 ağaç, learning_rate=0.1 |
| Klasik ML | SVM | RBF kernel |
| Derin Öğrenme | Autoencoder | Sadece normal trafikle eğitilir, reconstruction error tabanlı |
| Derin Öğrenme | LSTM | Binary sınıflandırma |
| Anomali Tespiti | Isolation Forest | Denetimsiz |
| Anomali Tespiti | LOF | Local Outlier Factor, novelty detection |

## Sonuçlar

### En İyi Model (F1-Score bazında)

| Veri Seti | En İyi Model | F1-Score | AUC-ROC | FPR |
|-----------|-------------|----------|---------|-----|
| NSL-KDD | XGBoost | %99.93 | %100.0 | %0.05 |
| UNSW-NB15 | XGBoost | %95.57 | %99.06 | %5.0 |
| CICIDS-2017 | XGBoost | %99.62 | %99.99 | %0.14 |

### F1-Score Karşılaştırması

![F1-Score Karşılaştırması](gorsel2_f1_bar.png)

### Performans Isı Haritası

![Isı Haritası](gorsel1_isi_haritasi.png)

### Confusion Matrix (XGBoost)

![Confusion Matrix](gorsel3_confusion_matrix.png)

### Cross-Dataset Genelleme Matrisi

![Cross-Dataset](gorsel5_cross_dataset.png)

## Proje Yapısı

```
├── IDS_Benchmark_2242.ipynb     # Ana notebook
├── README.md
├── nslkdd/                      # NSL-KDD veri seti (Kaggle'dan indirilir)
│   ├── KDDTrain+.txt
│   └── KDDTest+.txt
├── unsw/                        # UNSW-NB15 veri seti
│   ├── UNSW-NB15_1.csv ... 4.csv
│   ├── UNSW_NB15_training-set.csv
│   ├── UNSW_NB15_testing-set.csv
│   └── NUSW-NB15_features.csv
├── cic/                         # CICIDS-2017 veri seti
│   ├── Monday-WorkingHours.pcap_ISCX.csv
│   ├── Tuesday-WorkingHours.pcap_ISCX.csv
│   └── ...
├── benchmark_sonuclari.csv      # Tüm model sonuçları
├── cross_dataset_sonuclari.csv  # Cross-dataset test sonuçları
└── gorsel*.png                  # Görselleştirmeler
```

## Çalıştırma

**Gereksinimler:** Python 3.8+, 8GB+ RAM

```bash
pip install numpy pandas scikit-learn xgboost tensorflow imbalanced-learn shap seaborn matplotlib
```

1. Veri setlerini yukarıdaki Kaggle linklerinden indirip `nslkdd/`, `unsw/`, `cic/` klasörlerine çıkarın.
2. Notebook'u çalıştırın:
   - **Jupyter:** `jupyter notebook IDS_Benchmark_2242.ipynb`
   - **Google Colab:** Dosyayı yükleyin, zip'leri sol panele sürükleyin

Tüm hücreler sırayla çalıştırılmalıdır. Tahmini süre: ~10-15 dakika.

## Yöntem Özeti

- **Ön işleme:** Eksik/sonsuz değer temizliği, StandardScaler normalizasyonu, SMOTE sınıf dengeleme
- **Değerlendirme:** Accuracy, Precision, Recall, F1-Score, AUC-ROC, FPR
- **Açıklanabilirlik:** SHAP TreeExplainer ile özellik önemi analizi
- **Genelleme:** Cross-dataset transfer testi (normalize edilmiş özellik eşleştirmesi ile)

## Proje Aşamaları

Bu repo, üç aşamalı projenin **Aşama 1** çıktısıdır:

| Aşama | Durum | Açıklama |
|-------|-------|----------|
| 1. Model Seçimi | ✅ Tamamlandı | Offline benchmark — bu repo |
| 2. Gerçek Zamanlı Motor | 🔧 Geliştiriliyor | Near real-time tespit pipeline |
| 3. Web Görselleştirme | 📋 Planlandı | Dashboard ile canlı izleme |

## Kaynaklar

- Hakke, D. G. et al. (2025). *Performance Evaluation of Machine Learning-Based Intrusion Detection Using NSL-KDD, UNSW-NB15 and CICIDS2017 Datasets.* International Journal of Applied Mathematics, 38(3s), 447-469.
- [NSL-KDD Dataset](https://www.kaggle.com/datasets/hassan06/nslkdd)
- [UNSW-NB15 Dataset](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15)
- [CICIDS-2017 Dataset](https://www.kaggle.com/datasets/cicdataset/cicids2017)

## Lisans

Bu proje TÜBİTAK 2242 yarışması kapsamında geliştirilmiştir.
