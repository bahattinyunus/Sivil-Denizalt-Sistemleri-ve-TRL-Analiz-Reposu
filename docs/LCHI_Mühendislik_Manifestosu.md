# LCHI (Low-Cost High-Impact) Mühendislik Manifestosu

Bu manifesto, sivil denizaltı teknolojilerini erişilebilir, sürdürülebilir ve inovatif kılmak için benimsediğimiz temel mühendislik ilkelerini tanımlar.

## 1. LCHI Nedir?

**Low-Cost High-Impact (Düşük Maliyet - Yüksek Etki)**, geleneksel su altı endüstrisinin yüksek maliyet bariyerlerini aşmak için geliştirilmiş bir hibrit stratejidir. Amacımız, milyon dolarlık askeri/endüstriyel sistemlerin performansını, akıllı yazılım ve standart dışı (COTS - Commercial Off-The-Shelf) donanımlarla sağlamaktır.

## 2. Temel İlkeler

### I. Yazılım Tabanlı Zeka (Software over Hardware)
*   Pahalı ve hantal donanımlara (örneğin $50k'lık DVL sensörleri) güvenmek yerine, yapay zeka tabanlı görsel odometri (Visual Odometry) ve düşük maliyetli IMU füzyonlarına odaklanıyoruz.
*   Donanımın limitlerini, gelişmiş algoritmalarla (Edge-AI) zorluyoruz.

### II. Modülerlik ve Standartlaşma
*   Her proje için özel parça üretmek yerine, Blue Robotics gibi açık standartları benimseyen modüler yapıları tercih ediyoruz.
*   Hızlı prototipleme için 3D yazıcı ile üretilmiş basınç dayanımlı parçalar ve standart polimer teknolojilerini kullanıyoruz.

### III. Asimetrik Mühendislik
*   Mevcut "devlerin" (Triton, U-Boat Worx) kullandığı karmaşık hidrolik sistemler yerine, daha basit ama yüksek verimli fırçasız (brushless) elektrikli itki sistemlerini savunuyoruz.
*   "Fail-safe" mekanizmalarını karmaşık elektronikten ziyade temel fizik yasalarına (negatif yüzerlilik, manyetik bırakma sistemleri) dayandırıyoruz.

## 3. LCHI Uygulama Alanları

1.  **Otonom Navigasyon:** ROS2 Marine Stack ile otonom görev icrası.
2.  **Sensör Entegrasyonu:** Raspberry Pi/Jetson Nano tabanlı su altı veri toplama.
3.  **Haberleşme:** Akustik modem maliyetlerini düşüren yazılım tabanlı (SDR) akustik haberleşme.

## 4. Vizyon: Denizlerin Demokratikleşmesi

Denizaltı keşfi, sadece devletlerin veya multi-milyarderlerin tekelinde olmamalıdır. LCHI stratejisiyle, bilim insanları, sivil toplum kuruluşları ve bağımsız araştırmacıların okyanusun derinliklerine erişimini sağlamayı hedefliyoruz.

---
*"Karmaşıklık pahalıdır, sadelik ise paha biçilemez."*
