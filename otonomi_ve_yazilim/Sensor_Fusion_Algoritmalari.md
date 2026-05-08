# Sensör Füzyon Algoritmaları ve Sualtı Navigasyonu

Sualtında GPS sinyali bulunmadığı için (elektromanyetik dalgaların sönümlenmesi), navigasyon çoklu sensör verilerinin karmaşık algoritmalarla birleştirilmesine dayanır.

## 1. Veri Kaynakları

*   **IMU (Inertial Measurement Unit):** İvmeölçer ve Jiroskop verileri (6-DOF).
*   **Basınç Sensörü (Depth Sensor):** Derinlik bilgisi (Z ekseni).
*   **DVL (Doppler Velocity Log):** Tabana göre hız (Yüksek maliyetli).
*   **Visual Odometry:** Kamera görüntülerinden çıkarılan yer değiştirme (LCHI alternatifi).
*   **Akustik (USBL/LBL):** Görece yavaş ama mutlak konum bilgisi.

## 2. Kalman Filtresi ve Genişletilmiş Kalman Filtresi (EKF)

Sualtı navigasyonunda en yaygın kullanılan yöntem EKF'dir. 

### Süreç Akışı:
1.  **Tahmin (Prediction):** Bir önceki konum ve IMU verilerine dayanarak yeni konumun tahmin edilmesi.
2.  **Güncelleme (Update):** Basınç sensörü veya Visual Odometry verisi geldiğinde tahmindeki hatanın düzeltilmesi.

## 3. LCHI Yaklaşımı: Visual-Inertial Odometry (VIO)

Pahalı DVL sensörleri yerine, aşağıya bakan bir kamera ve düşük maliyetli bir IMU kullanarak "Optik Akış" (Optical Flow) tabanlı navigasyon geliştiriyoruz.

*   **Zorluklar:** Suyun bulanıklığı, yetersiz ışık, tabandaki doku eksikliği.
*   **Çözümler:** Yapay zeka tabanlı görüntü iyileştirme ve adaptif eşikleme algoritmaları.

## 4. ROS2 `robot_localization` Entegrasyonu

ROS2 ekosisteminde, tüm bu veriler `/odom` ve `/imu` topic'leri üzerinden `ekf_node`'a beslenerek `/odometry/filtered` çıktısı üretilir.

---
*Mühendislik Notu: Navigasyon, hata payının zamanla birikmesine (drift) karşı verilen bir savaştır.*
