# Derin Öğrenme ile Sahte Haber Tespiti

Bu proje, Doğal Dil İşleme (NLP) ve Derin Öğrenme teknikleri kullanılarak sahte haberlerin otomatik olarak tespit edilmesini amaçlamaktadır. LSTM tabanlı bir sinir ağı modeli eğitilerek haber metinleri sahte veya gerçek olarak sınıflandırılmıştır.

---

## Proje Özeti

Projenin amacı, haber metinlerini analiz ederek sahte içerikleri ayırt edebilen bir yapay zeka sistemi geliştirmektir. Çalışma kapsamında:

- Veri temizleme ve ön işleme
- Tokenizasyon ve padding
- Derin öğrenme modeli eğitimi
- Model değerlendirme
- Görsel analizler

adımları uygulanmıştır.

Model test verisi üzerinde yaklaşık **%99 doğruluk** elde etmiştir.

---

## Veri Seti

Kullanılan veri seti Kaggle üzerindeki Fake and Real News Dataset’tir.

Veri seti:

- Sahte haberler
- Gerçek haberler
- Haber metinleri ve başlıkları

içermektedir.

Metinler modele verilmeden önce temizlenmiş ve sayısal formata dönüştürülmüştür.

---

## Model Mimarisi

Model aşağıdaki katmanlardan oluşmaktadır:

- Embedding katmanı
- LSTM katmanı
- Dropout katmanı
- Dense çıktı katmanı

Bu yapı metindeki bağlamsal ilişkileri öğrenerek güçlü sınıflandırma yapabilmektedir.

---

## Eğitim Sonuçları

- Doğruluk oranı: ~%99
- Düşük hata oranı
- Güçlü genelleme performansı

Confusion matrix ve performans metrikleri modelin güvenilir olduğunu göstermektedir.

---

## Gerçek Hayat Kullanımı

Bu sistem gerçek hayatta:

- Sosyal medya moderasyonu
- Haber doğrulama sistemleri
- Otomatik içerik filtreleme
- Bilgi güvenliği uygulamaları

gibi alanlarda kullanılabilir.

Sahte haber tespiti, dijital çağda bilgi güvenliği açısından kritik öneme sahiptir.

---

## Dosyalar

- `fake_news_model.h5` → eğitilmiş model
- Notebook → proje kodları
- README.md → proje açıklaması

---

## Kullanılan Teknolojiler

- Python
- TensorFlow / Keras
- NLP teknikleri
- LSTM Derin Öğrenme
- Scikit-learn
- Google Colab

---

## Yazar

Bu proje NLP ve Derin Öğrenme odaklı bir veri bilimi ödevi kapsamında geliştirilmiştir.
