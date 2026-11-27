# FET445-Chicago-Crime-Arrest

Bu depo, **Veri Madenciliği (FET445)** dersi kapsamında hazırlanan **"Olay Anı Suç ve Mekan Özelliklerinden Tutuklama Kararı Öngörülebilir mi?"** başlıklı sınıflandırma projesinin dokümanlarını, analiz notebook'larını ve kodlarını içermektedir.

## Ekip Üyeleri
* **Özgenur Güre** — 23040101015
* **Irmak Arkıoğullarından** — 23040101064

## Proje Özeti
* **Rota / Görev Türü:** Sınıflandırma (Binary Classification)
* **Hedef Değişken:** `Arrest` (`True / False` — olayın tutuklama/gözaltı ile sonuçlanma durumu)
* **Veri Seti:** [Chicago Crime Dataset (Kaggle)](https://www.kaggle.com/datasets/chicago/chicago-crime) — 2021–2022 yıllarına ait yaklaşık 450.000–480.000 kayıtlık alt küme
* **Karşılaştırılan Modeller:**
  * Çoğunluk Sınıfı Temel Modeli (`DummyClassifier`)
  * Lojistik Regresyon (`LogisticRegression`)
  * k-En Yakın Komşu (`KNeighborsClassifier`)
  * XGBoost (`XGBClassifier`)

## Depo Yapısı
```text
├── README.md
├── notebooks/      # Veri hazırlığı, EDA ve modelleme notebook'ları
├── scripts/        # Veri indirme ve filtreleme betikleri
├── reports/        # Proje Önerisi (ProjectOutline.pdf) ve Final Raporu (ProjectReport.pdf)
└── presentation/   # Sunum videosu (.mp4)
