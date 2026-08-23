# Otonom Mini UGV — Proje Yol Haritası

Bu doküman, Otonom Mini UGV projesinin öğrenme, geliştirme, test ve entegrasyon aşamalarını tanımlar.

Projenin temel yaklaşımı:

**Öğren → Uygula → Ölç → Test Et → Dokümante Et → Entegre Et**

Her aşama tamamlanmadan bir sonraki aşamaya geçilmemesi hedeflenmektedir.

---

# Aşama 0 — Proje Kurulumu ve Sistem Tanımlama

## Amaç

Projeyi doğrudan kod veya donanım geliştirmeyle başlatmak yerine, mühendislik yaklaşımıyla tanımlamak ve proje altyapısını oluşturmak.

## Yapılacaklar

- GitHub repository oluşturulması
- Repository klasör yapısının hazırlanması
- Projenin amacının tanımlanması
- Sistem kapsamının belirlenmesi
- İlk sistem gereksinimlerinin yazılması
- Uzun vadeli geliştirme yol haritasının oluşturulması
- Proje milestone yapısının belirlenmesi
- Dokümantasyon sisteminin oluşturulması

## Çıktılar

- `README.md`
- `docs/ROADMAP.md`
- `docs/REQUIREMENTS.md`
- `labs/README.md`

## Tamamlanma Kriteri

Aşağıdaki dokümanlar hazırlanmış ve GitHub repository'ye eklenmiş olmalıdır:

- [x] Repository oluşturuldu
- [x] Repository yapısı oluşturuldu
- [x] README oluşturuldu
- [x] ROADMAP oluşturuldu
- [ ] REQUIREMENTS oluşturuldu
- [ ] Labs dokümantasyonu oluşturuldu
- [ ] Stage 0 commit'i oluşturuldu

## Milestone

`v0.1 — Proje Tanımlama`

---

# Aşama 1 — Elektrik ve Elektronik Temelleri

## Amaç

ESP32 programlamaya veya motor kontrolüne geçmeden önce temel elektrik ve elektronik bilgisini uygulamalı olarak öğrenmek.

Bu aşamada amaç yalnızca devre kurmak değil, devrenin neden çalıştığını anlamaktır.

## Öğrenilecek Konular

- Elektrik nedir?
- Gerilim
- Akım
- Direnç
- Ohm Kanunu
- Elektriksel güç
- Seri ve paralel devreler
- Breadboard yapısı
- Direnç renk kodları
- Multimetre kullanımı
- LED
- Buton
- Potansiyometre
- Diyot
- Kondansatör
- Transistör
- MOSFET temel mantığı
- Motorların temel elektriksel çalışma prensibi
- Devre güvenliği

## Kullanılacak Araçlar

- Breadboard
- Multimetre
- Dirençler
- LED'ler
- Buton
- Potansiyometre
- Diyotlar
- Kondansatörler
- BC547 transistör
- Jumper kablolar

ESP32 bu aşamada yalnızca gerektiğinde düşük gerilimli kaynak veya deney platformu olarak kullanılacaktır.

## Öğrenme Kaynağı

Ana eğitim:

**Udemy — Temel Elektrik-Elektronik Kursu**

Kurs tek seferde bitirilmeyecek.

İlerleme modeli:

**Kurs konusu → Fiziksel deney → Ölçüm → Sonuç → Dokümantasyon**

## Planlanan Laboratuvarlar

- LAB-01 — LED ve seri direnç
- LAB-02 — Multimetre ile gerilim ölçümü
- LAB-03 — Direnç ölçümü
- LAB-04 — Breadboard bağlantı testi
- LAB-05 — Seri ve paralel dirençler
- LAB-06 — Buton devresi
- LAB-07 — Potansiyometre ve gerilim bölücü
- LAB-08 — Diyot testi
- LAB-09 — Kondansatör şarj/deşarj
- LAB-10 — Transistör ile yük anahtarlama

Laboratuvar numaraları eğitim ilerledikçe değiştirilebilir.

## Tamamlanma Kriteri

Aşağıdaki sorular uygulamalı olarak cevaplanabilmelidir:

- Gerilim ve akım arasındaki fark nedir?
- Bir devrede direnç neden kullanılır?
- LED neden seri dirençle kullanılmalıdır?
- Multimetre ile gerilim nasıl ölçülür?
- Multimetre ile direnç nasıl ölçülür?
- Breadboard iç bağlantıları nasıl çalışır?
- Diyot neden tek yönde iletim sağlar?
- Kondansatör ne işe yarar?
- Transistör neden elektronik anahtar olarak kullanılabilir?

## Milestone

`v0.2 — Elektronik Temelleri`

---

# Aşama 2 — ESP32 ve Gömülü Sistem Temelleri

## Amaç

Elektronik temellerini gerçek bir mikrodenetleyici üzerinde uygulamak ve gömülü yazılım geliştirme yaklaşımını öğrenmek.

## Platform

- ESP32
- ESP-IDF
- C / C++
- FreeRTOS

## Öğrenilecek Konular

- Mikrodenetleyici nedir?
- ESP32 mimarisine giriş
- GPIO
- Digital Input / Output
- Pull-up / Pull-down
- ADC
- PWM
- Interrupt
- Timer
- Task kavramı
- FreeRTOS temelleri
- I2C
- UART
- SPI
- Sensör sürücüsü geliştirme
- Serial debugging
- Logic Analyzer kullanımı

## Planlanan Uygulamalar

- GPIO ile LED kontrolü
- Buton okuma
- Potansiyometrenin ADC ile okunması
- PWM ile LED parlaklık kontrolü
- Buzzer kontrolü
- DHT11 sensörü
- HC-SR04 mesafe sensörü
- SSD1306 OLED
- I2C analizi
- UART analizi
- Logic Analyzer ile sinyal inceleme

## Tamamlanma Kriteri

ESP32 üzerinde birden fazla çevre birimi aynı anda yönetilebilmeli ve yazılım görevleri modüler olarak geliştirilebilmelidir.

## Milestone

`v0.3 — Embedded Platform`

---

# Aşama 3 — Motor, Mekanik ve Hareket Kontrolü

## Amaç

Mini UGV'nin fiziksel hareket sistemini oluşturmak.

Donanım seçimleri bu aşamaya gelindiğinde, gerçek sistem gereksinimleri doğrultusunda yapılacaktır.

## Öğrenilecek Konular

- DC motor çalışma prensibi
- Motor akımı
- Stall current
- Back-EMF
- Flyback koruması
- H-Bridge
- Motor sürücüler
- PWM ile hız kontrolü
- Encoder
- RPM ölçümü
- Tekerlek hızı
- PID kontrol
- Diferansiyel sürüş
- Mekanik tasarım temelleri
- Şasi tasarımı
- 3D baskı temel prensipleri

## Yapılacaklar

- Motor seçimi
- Motor sürücü seçimi
- Batarya ve güç mimarisi
- Tekerlek seçimi
- Encoder entegrasyonu
- Manuel ileri/geri hareket
- Sağ/sol dönüş
- Hız kontrolü
- PID tabanlı tekerlek hız kontrolü
- İlk fiziksel araç prototipi

## Tamamlanma Kriteri

Araç kontrollü şekilde:

- ileri,
- geri,
- sağ,
- sol

hareket edebilmeli ve tekerlek hızları geri bildirim kullanılarak kontrol edilebilmelidir.

## Milestone

`v0.4 — Drive-by-Wire UGV`

---

# Aşama 4 — Linux, Modern C++ ve Ağ Haberleşmesi

## Amaç

Mini UGV'nin mikrodenetleyici seviyesinin üzerine daha gelişmiş bir yazılım ve haberleşme katmanı eklemek.

## Öğrenilecek Konular

- Linux temelleri
- Linux terminali
- Process ve thread
- Modern C++
- CMake
- TCP
- UDP
- Socket programlama
- Veri paketleri
- Serialization
- Telemetri mimarisi
- Haberleşme hataları
- Timeout
- Retry
- Heartbeat

## Uygulamalar

- ESP32 → PC telemetri
- PC → ESP32 komut gönderimi
- TCP/UDP prototipleri
- Bağlantı kaybı tespiti
- Heartbeat sistemi
- Uzaktan kontrol protokolü

## Tamamlanma Kriteri

Mini UGV ile bilgisayar arasında güvenilir çift yönlü haberleşme kurulmuş olmalıdır.

## Milestone

`v0.5 — Networked UGV`

---

# Aşama 5 — IMU, Odometri ve Sensör Füzyonu

## Amaç

Aracın kendi hareketini ve yönelimini tahmin edebilmesini sağlamak.

## Öğrenilecek Konular

- IMU
- Accelerometer
- Gyroscope
- Bias
- Noise
- Encoder odometrisi
- Diferansiyel sürüş kinematiği
- Pose
- Heading
- Sensör kalibrasyonu
- Complementary Filter
- Sensör füzyonu

## Uygulamalar

- Tekerlek encoder verisi
- Mesafe hesabı
- Dönüş açısı hesabı
- IMU verisi
- Encoder + IMU karşılaştırması
- Basit sensör füzyonu
- Aracın tahmini pozisyonunun hesaplanması

## Milestone

`v0.6 — Localization`

---

# Aşama 6 — Otonom Davranış ve Navigasyon

## Amaç

Mini UGV'nin çevresinden aldığı verilere göre bağımsız kararlar verebilmesini sağlamak.

## Öğrenilecek Konular

- State Machine
- Behaviour Architecture
- Engel algılama
- Karar verme
- Basit rota planlama
- Waypoint
- Recovery behaviour
- Fail-safe behaviour
- Watchdog

## Planlanan Modlar

- MANUAL
- IDLE
- AUTONOMOUS
- OBSTACLE_AVOIDANCE
- FAILSAFE
- EMERGENCY_STOP

## Uygulamalar

- Engel algılandığında durma
- Engel etrafından kaçınma
- Belirlenen hedefe ilerleme
- Haberleşme kaybında güvenli duruş
- Sensör arızasında fail-safe davranış

## Milestone

`v0.7 — Autonomous Behaviour`

---

# Aşama 7 — Kamera ve Bilgisayarlı Görü

## Amaç

Aracın yalnızca mesafe sensörleriyle değil, kamera üzerinden de çevresini algılamasını sağlamak.

## Planlanan Sistem

Mevcut bir akıllı telefon, sökülmeden kamera modülü olarak kullanılabilir.

Görüntü işleme başlangıçta araç üzerinde değil, bilgisayar tarafında gerçekleştirilecektir.

## Öğrenilecek Konular

- Kamera görüntüsü
- Video streaming
- OpenCV
- Görüntü işleme
- Object Detection
- YOLO
- ONNX
- Inference
- FPS
- Latency

## Uygulamalar

- Kablosuz kamera yayını
- PC tarafında görüntü alma
- OpenCV ile görüntü işleme
- Nesne tespiti
- Tespit sonuçlarının telemetri sistemine aktarılması

## Milestone

`v0.8 — Vision Enabled UGV`

---

# Aşama 8 — Yer Kontrol İstasyonu ve Telemetri

## Amaç

Aracın durumunun tek bir operatör ekranından izlenmesini ve kontrol edilmesini sağlamak.

## Planlanan Teknolojiler

- ASP.NET Core
- Web API
- PostgreSQL
- SignalR
- Docker

Kesin teknoloji seçimleri ilgili aşamada yeniden değerlendirilecektir.

## Planlanan Özellikler

- Araç bağlantı durumu
- Batarya durumu
- Sensör verileri
- Motor hızları
- Araç modu
- Kamera görüntüsü
- Telemetri
- Olay kayıtları
- Uzaktan kontrol
- Acil durdurma

## Milestone

`v0.9 — Ground Control Station`

---

# Aşama 9 — Sistem Entegrasyonu, Test ve Güvenlik

## Amaç

Tüm alt sistemleri tek bir güvenilir UGV platformunda birleştirmek.

## Yapılacaklar

- Sistem entegrasyonu
- Alt sistem testleri
- Entegrasyon testleri
- Hata senaryoları
- Haberleşme kaybı testi
- Sensör arızası testi
- Motor arızası senaryoları
- Güç problemi senaryoları
- Emergency Stop doğrulaması
- Fail-safe testleri
- Uzun süre çalışma testleri
- Performans ölçümü
- Hata kayıt sistemi

## Mühendislik Dokümantasyonu

Proje sonunda aşağıdaki çıktılar hedeflenmektedir:

- Sistem mimarisi
- Yazılım mimarisi
- Elektronik bağlantı şemaları
- Mekanik tasarım
- Test sonuçları
- Gereksinim doğrulama tablosu
- Risk değerlendirmesi
- Demo videosu
- Teknik proje raporu
- GitHub dokümantasyonu

## Final Milestone

`v1.0 — Autonomous Mini UGV`

---

# Sürüm Planı

| Sürüm | Açıklama |
|---|---|
| `v0.1` | Proje Tanımlama |
| `v0.2` | Elektronik Temelleri |
| `v0.3` | ESP32 ve Gömülü Sistem Platformu |
| `v0.4` | Drive-by-Wire UGV |
| `v0.5` | Ağ Bağlantılı UGV |
| `v0.6` | Konumlandırma ve Sensör Füzyonu |
| `v0.7` | Otonom Davranış |
| `v0.8` | Bilgisayarlı Görü |
| `v0.9` | Yer Kontrol İstasyonu |
| `v1.0` | Final Otonom Mini UGV |

---

# Temel Proje Prensipleri

Bu proje boyunca aşağıdaki prensiplere bağlı kalınacaktır:

1. Öğrenilmemiş bir teknoloji yalnızca projeyi daha gelişmiş göstermek amacıyla kullanılmayacaktır.
2. Donanım bileşenleri ihtiyaç oluşmadan satın alınmayacaktır.
3. Her alt sistem bağımsız olarak test edilmeden ana sisteme entegre edilmeyecektir.
4. Ölçülebilir sonuçlar mümkün olduğunca kayıt altına alınacaktır.
5. GitHub commit geçmişi projenin gerçek gelişimini yansıtacaktır.
6. Dokümantasyon geliştirme sürecinin bir parçası olacaktır.
7. Güvenlik ve fail-safe davranışlar sonradan eklenen özellikler değil, sistem tasarımının parçası olarak değerlendirilecektir.