# Otonom Mini UGV — Sistem Gereksinimleri

Bu doküman, Otonom Mini UGV projesinin sistem seviyesindeki temel gereksinimlerini tanımlar.

Gereksinimler proje ilerledikçe güncellenecek, detaylandırılacak ve test sonuçlarıyla doğrulanacaktır.

---

# 1. Gereksinim Yazım Kuralları

Her gereksinim benzersiz bir kimlik ile takip edilir.

Kullanılan temel kimlik yapısı:

```text
REQ-SYS-XXX  → Genel sistem gereksinimleri
REQ-MOT-XXX  → Hareket ve motor sistemi
REQ-SEN-XXX  → Sensör sistemi
REQ-COM-XXX  → Haberleşme sistemi
REQ-AUT-XXX  → Otonom davranışlar
REQ-VIS-XXX  → Kamera ve bilgisayarlı görü
REQ-GCS-XXX  → Yer kontrol istasyonu
REQ-SAF-XXX  → Güvenlik ve fail-safe
REQ-SW-XXX   → Yazılım gereksinimleri
REQ-PWR-XXX  → Güç sistemi
REQ-MEC-XXX  → Mekanik sistem