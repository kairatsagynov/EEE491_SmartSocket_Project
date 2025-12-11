# EEE 491: IoT Tabanlı Akıllı Priz (Ev Enerji Yönetimi) Projesi

Bu depo, EEE 491 Mühendislik Tasarımı I dersi kapsamında geliştirilen 'IoT Tabanlı Akıllı Priz' projesine ait tüm kodları ve simülasyon dosyalarını içermektedir.

**Proje Amacı:** Evdeki elektrikli cihazların anlık güç tüketimini doğru bir şekilde ölçmek ve kullanıcıyı 3 zaman dilimli tarifeye göre otomatik optimizasyon yaparak enerji tasarrufuna yönlendirmektir.

## ⚙️ Gereksinimler ve Çözümler

| Gereksinim | Hedef Değer | Kanıt Dosyası |
| :--- | :--- | :--- |
| **Ölçüm Hatası** | $\le \pm 2\%$ | `HLW8012_Accuracy_Calibration.m` |
| **Enerji Tasarrufu** | $\ge 10\%$ | `Energy_Savings_Proof.m` |
| **Ana Kontrol Birimi** | ESP32 | `[Buraya ESP32 Ana Kod Dosyası Adı]` |

## 📁 MATLAB Simülasyon Dosyaları

Bu klasör, Design Report'ta sunulan mühendislik gereksinimlerinin karşılandığını kanıtlayan iki temel simülasyon dosyasını içerir.

### 1. HLW8012_Accuracy_Calibration.m
* **Amaç:** HLW8012 ölçüm modülünün performansını doğrulamak ve En Küçük Kareler (Least Squares) yöntemiyle lineer kalibrasyon uygulayarak ölçüm hatasının **%2'nin altında** kaldığını kanıtlamak.

### 2. Energy_Savings_Proof.m
* **Amaç:** Projenin ana pazarlama gereksinimi olan **%10 ve üzeri** enerji tasarrufunun, 3-tarifeli (Peak, Normal, Cheap) yönetim stratejisi sayesinde sağlandığını matematiksel olarak göstermek.

## 🔗 İletişim

* **Mobil Uygulama / Dashboard:** MQTT İletişimi
* **Takım Çalışması Yönetimi:** Trello
* **Design Report:** (Rapor dosyasına ait link/konum)
