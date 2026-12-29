# FET445-Chicago-Crime-Arrest

Bu depo, **Veri Madenciliği (FET445)** dersi kapsamında hazırlanan **"Olay Anı Suç ve Mekan Özelliklerinden Tutuklama Kararı Öngörülebilir mi?"** başlıklı ikili sınıflandırma projesinin dokümanlarını, analiz notebook'larını, çıktılarını ve kodlarını içermektedir.

## Ekip Üyeleri
- **Özgenur Güre** — 23040101015
- **Irmak Arkıoğullarından** — 23040101064

## Proje Özeti
- **Rota / Görev Türü:** İkili Sınıflandırma (Binary Classification)
- **Hedef Değişken:** `Arrest` (`True / False` — olayın tutuklama/gözaltı ile sonuçlanma durumu)
- **Veri Seti:** [Chicago Crime Dataset (Kaggle)](https://www.kaggle.com/datasets/chicago/chicago-crime) — 2021–2022 yıllarına ait 450.587 kayıtlık alt küme
- **Ön İşleme:** `ColumnTransformer` ile sayısal/zamansal ve kategorik alanların dönüşümü (`OneHotEncoder(min_frequency=50)` sonrası **984 özellik**)
- **Karşılaştırılan Modeller:**
  - Çoğunluk Sınıfı Temel Modeli (`DummyClassifier`)
  - Dengelenmiş Lojistik Regresyon (`LogisticRegression`)
  - k-En Yakın Komşu (`KNeighborsClassifier`)
  - `HistGradientBoostingClassifier` ve `SelectKBest` karşılaştırmaları
  - **En İyi Model:** Ayarlanmış `XGBClassifier` (`n_estimators=250`, `max_depth=6`)

## Temel Bulgular
- **Test PR-AUC:** `0.7212` (ayarlanmış XGBoost ile en yüksek performans)
- **Öznitelik Önemi:** Ağaç bölünmelerinde en yüksek ağırlık olayın hukuki ve kayıt sınıflarında toplanmıştır; `Description_UNLAWFUL POSSESSION - HANDGUN`, `Primary Type_NARCOTICS`, `FBI Code` ve `IUCR` alt kodları öne çıkmaktadır.
- **Yorum Notu:** Kod ve kategori ağırlıkları nedensellik değil göreli bilgi kazancı gösterir; kayıt/sınıflandırma sızıntısı ve zaman-mekan etkileri ablasyon çalışmalarıyla ayrıca değerlendirilmelidir.

## Depo Yapısı
```text
├── README.md
├── requirements.txt
├── notebooks/
│   └── FET445_KriminolojiML_Chicago_Crime.ipynb
├── artifacts/
│   ├── eda_overview.png
│   ├── final_test_evaluation.png
│   └── split_indices_seed42.json
├── scripts/        # Veri indirme, filtreleme ve yedekleme betikleri
├── reports/        # Proje Önerisi (ProjectOutline.pdf) ve Final Raporu (ProjectReport.pdf)
└── presentation/   # Sunum videosu (.mp4)
