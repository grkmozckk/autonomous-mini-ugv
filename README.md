# Otonom Mini UGV

Elektronik, gömülü sistemler, robotik, haberleşme, otonomi, bilgisayarlı görü ve sistem entegrasyonu konularını uygulamalı olarak öğrenmek amacıyla geliştirilen modüler bir **Otonom Mini İnsansız Kara Aracı (UGV)** projesidir.

> **Mevcut Sürüm:** v0.1 — Proje Tanımlama  
> **Mevcut Aşama:** Aşama 0 — Proje Kurulumu ve Sistem Tanımlama

---

## Proje Hakkında

Otonom Mini UGV projesinin amacı, küçük ölçekli bir insansız kara aracını plansız şekilde doğrudan geliştirmek yerine, mühendislik yaklaşımıyla aşamalı olarak tasarlamak ve geliştirmektir.

Bu proje yalnızca hareket eden bir robot yapmak için oluşturulmamıştır.

Proje boyunca aşağıdaki alanlarda teorik bilgi edinilmesi ve bu bilgilerin gerçek uygulamalarla pekiştirilmesi hedeflenmektedir:

- Temel elektrik ve elektronik
- Gömülü sistemler
- ESP32 ve ESP-IDF
- Embedded C/C++
- FreeRTOS
- Sensörler
- Haberleşme protokolleri
- Motor kontrolü
- Encoder kullanımı
- PID kontrol
- Linux
- Modern C++
- TCP/UDP haberleşmesi
- Telemetri
- IMU
- Odometri
- Sensör füzyonu
- Otonom davranışlar
- Bilgisayarlı görü
- Yer kontrol istasyonu
- Sistem testleri
- Hata yönetimi ve güvenli çalışma

---

## Geliştirme Yaklaşımı

Projede aşağıdaki mühendislik yaklaşımı izlenecektir:

**Öğren → Uygula → Ölç → Test Et → Dokümante Et → Entegre Et**

Her sistem, araca doğrudan entegre edilmeden önce bağımsız olarak öğrenilecek ve test edilecektir.

Genel ilerleme yapısı:

```text
Elektrik ve Elektronik Temelleri
        ↓
ESP32 ve Gömülü Yazılım
        ↓
Sensörler ve Haberleşme
        ↓
Motor ve Hareket Kontrolü
        ↓
Linux ve Ağ Haberleşmesi
        ↓
Konumlandırma
        ↓
Otonomi
        ↓
Bilgisayarlı Görü
        ↓
Yer Kontrol İstasyonu
        ↓
Sistem Entegrasyonu ve Test