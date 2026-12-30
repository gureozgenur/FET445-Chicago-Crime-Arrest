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
'''text
├── README.md
├── requirements.txt
├── notebooks/
│   └── FET445_KriminolojiML_Chicago_Crime.ipynb
├── artifacts/
│   ├── eda_overview.png
│   ├── outlier_analysis.png
│   ├── correlation_analysis.png
│   ├── final_test_evaluation.png
│   ├── feature_importance.png
│   ├── split_indices_seed42.json
│   ├── l1_selected_features.csv
│   └── model_comparison.csv
├── reports/
│   ├── ProjectOutline.pdf
│   └── ProjectReport.pdf
└── presentation/
    └── Presentation.mp4
'''
## Projenin Çalıştırılması

1. GitHub deposunu bilgisayarınıza indirin veya klonlayın.
2. Gerekli Python kütüphanelerini `pip install -r requirements.txt` komutuyla yükleyin.
3. Veri setini belirtilen Kaggle bağlantısından indirin ve 2021–2022 yıllarına ait kayıtları hazırlayın.
4. `notebooks/` klasöründeki Jupyter Notebook dosyasını Google Colab veya Jupyter Notebook ortamında açın.
5. Veri seti dosya yollarını çalışma ortamınıza göre düzenleyin.
6. Notebook hücrelerini sırasıyla çalıştırın.

Deneylerde tekrarlanabilirliği desteklemek amacıyla `random_state=42` kullanılmıştır. Veri seti %80 eğitim ve %20 test olarak ayrılmış, model değerlendirmelerinde beş katlı tabakalı çapraz doğrulama uygulanmıştır.

## Öznitelik Seçimi

- Mutual Information ve SelectKBest tabanlı filtre yöntemi
- L1 düzenlileştirmesi ve SelectFromModel tabanlı gömülü yöntem
- L1 yöntemiyle 984 öznitelikten 452 özniteliğe inilerek %54,07 oranında azaltma sağlanmıştır.

## Nihai Model Performansı

| Performans Ölçütü | Sonuç |
|---|---:|
| CV PR-AUC | 0.7182 |
| Test PR-AUC | 0.7212 |
| Test ROC-AUC | 0.8975 |
| Test F1 | 0.5033 |

## Etik Değerlendirme

Bu proje akademik araştırma amacıyla hazırlanmıştır. Model sonuçları bireylerin suçluluğunu ifade etmemekte olup otomatik adli karar verme amacıyla kullanılmamalıdır.
