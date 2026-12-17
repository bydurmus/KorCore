
# KORCORE

### Bağımsız C++20 Yapay Zekâ Çıkarım Motoru

KORCORE, büyük dil modellerini yerel donanımlarda çalıştırmak amacıyla sıfırdan geliştirilen, C++20 tabanlı bağımsız bir yapay zekâ çıkarım motorudur.

Proje; CPU, GPU, RAM ve depolama kaynaklarının verimli kullanılmasına odaklanarak büyük dil modellerinin tüketici donanımlarında çalıştırılmasını hedeflemektedir.

KORCORE, temel çalışma mimarisinde llama.cpp kullanmak yerine kendi çıkarım motorunu ve yürütme altyapısını geliştirmektedir.

---
## TEST BİLGİLERİ
Testler 
RTX 3050 3/4 GB , 10 GB RAM , i5 12. nesil / 8 Çekirdek üzerinde yapılmıştır

## Temel Özellikler

- **Bağımsız Motor Mimarisi:** C++20 ile geliştirilen özgün çıkarım altyapısı.
- **GGUF Desteği:** GGUF formatındaki model dosyalarını yükleme ve işleme.
- **CPU Çalıştırma:** AVX2 destekli işlemci tabanlı çıkarım.
- **GPU Hızlandırma:** GPU kaynaklarının çıkarım süreçlerinde kullanılması.
- **Bellek Yönetimi:** Bellek tahsisi ve kaynak kullanımının optimizasyonu.
- **MoE Desteği:** Mixture of Experts mimarileri üzerinde geliştirme ve optimizasyon çalışmaları.
- **Büyük Model Çalıştırma:** Sınırlı donanım kaynaklarıyla büyük modelleri çalıştırmaya yönelik altyapı.
- **Yerel Çalıştırma:** Zorunlu bulut bağlantısı olmadan yerel model çalıştırma.

## Motor Mimarisi

KORCORE, kendi çıkarım ve model yürütme altyapısı üzerine inşa edilmektedir.

| Bileşen | Teknoloji |
|---|---|
| Çekirdek motor | C++20 |
| Model formatı | GGUF |
| Hedef platform | Windows x64 |
| İşlemci optimizasyonu | AVX2 |
| Çalıştırma altyapısı | Bağımsız motor |
| Model mimarileri | Dense / MoE |

## Donanım Kaynak Yönetimi

KORCORE, model çalıştırma süreçlerinde farklı donanım kaynaklarından yararlanmayı hedeflemektedir.

- CPU işlem gücü
- GPU bellek kullanımı
- Sistem RAM yönetimi
- Depolama tabanlı model yönetimi

Temel amaç, donanım sınırlamalarının etkisini azaltarak daha büyük modellerin erişilebilir donanımlarda çalıştırılabilmesidir.

## MoE (Mixture of Experts) Optimizasyonu

KORCORE'un önemli geliştirme alanlarından biri MoE mimarisine sahip büyük dil modelleridir.

Bu kapsamda:

- Uzman (Expert) yürütme süreçleri
- Bellek kullanımının iyileştirilmesi
- İşlem kaynaklarının verimli kullanılması
- Model yürütme süreçlerinin optimizasyonu

üzerinde çalışmalar yürütülmektedir.

## Performans Testleri

KORCORE, farklı çıkarım altyapılarıyla karşılaştırmalı performans testlerine tabi tutulmaktadır.

Test kayıtları ve benchmark görselleri aşağıda paylaşılmıştır.

### Benchmark Sonuçları

| Test | Görsel |
|---|---|
| Benchmark 01 | ![Benchmark 1](benchmark1.png) |
| Benchmark 02 | ![Benchmark 2](benchmark2.png) |
| Benchmark 03 | ![Benchmark 3](benchmark3.png) |
| Benchmark 04 | ![Benchmark 4](benchmark4.png) |

Performans sonuçları; kullanılan donanım, model mimarisi, quantization seviyesi, bağlam uzunluğu ve çalışma ayarlarına göre değişiklik gösterebilir.

## Geliştirme Hedefleri

- Farklı dil modeli mimarileriyle uyumluluğun genişletilmesi.
- Çıkarım performansının artırılması.
- Farklı model aileleri için ortak bir motor mimarisinin geliştirilmesi.
- CPU ve GPU kaynaklarının daha verimli koordinasyonu.
- MoE modellerinin daha verimli çalıştırılması.
- Bellek yönetiminin iyileştirilmesi.
- Donanım uyumluluğunun genişletilmesi.

## Kullanılan Teknolojiler

- C++20
- GGUF
- AVX2
- Yerel çıkarım mimarisi
- CPU ve GPU hesaplama altyapıları

## Kaynak Kodları

**GitHub:** https://github.com/bydurmus/KorCore

## Ticari Lisanslama ve Teknoloji Transferi

KORCORE, bağımsız olarak geliştirilen bir yazılım teknolojisidir.

Proje kapsamında aşağıdaki ticari iş birliklerine açıktır:

- Kaynak kodu lisanslama.
- Yazılım ve teknoloji transferi.
- Kurumsal entegrasyon.
- Stratejik teknoloji ortaklığı.
- Kaynak kodlarının ve motor teknolojisinin devri.
- Şirket bünyesinde geliştirme ve kullanım anlaşmaları.

Teknolojiyi değerlendirmek, kaynak kodlarını incelemek veya ticari iş birliği görüşmesi gerçekleştirmek isteyen kurumlar iletişime geçebilir.

**Geliştirici:** Yusuf Barış Durmuş

**Proje:** KORCORE

**GitHub:** https://github.com/bydurmus/KorCore

---

*KORCORE — Bağımsız Çıkarım Teknolojisi.*
