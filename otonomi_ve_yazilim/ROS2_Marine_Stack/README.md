# ROS2 Marine Stack

Bu dizin, sivil denizaltı sistemleri için özelleştirilmiş ROS2 (Humble/Iron) navigasyon ve kontrol yığınını içerir.

## Mimari Yapı

```text
ros2_marine_stack/
├── marine_description/      # URDF ve Mesh dosyaları
├── marine_control/          # PID ve Thrust-Mapping algoritmaları
├── marine_navigation/       # Nav2 entegrasyonu ve EKF konfigürasyonu
├── marine_sensors/          # Sualtı sensör sürücüleri (Pressure, IMU, Sonar)
└── marine_bringup/          # Launch dosyaları
```

## Temel Bileşenler

### 1. Thrust Mapping
Denizaltının motor dizilimine (örneğin 6 veya 8 motorlu BlueROV konfigürasyonu) göre kontrolcüden gelen (x, y, z, roll, pitch, yaw) komutlarını her bir motora güç komutu olarak dağıtır.

### 2. Navigasyon (Nav2)
Su altındaki engellerden kaçınma ve verilen koordinatlara (Waypoints) otonom gitme yeteneği sağlar.

### 3. Simulation (Gazebo/Ignition)
Gerçek donanım testi öncesinde, suyun kaldırma kuvveti ve sürtünme katsayılarının modellendiği sanal ortam testleri.

---
*Geliştirme Notu: ROS2 Marine Stack, yüksek determinizm ve modülerlik için tasarlanmıştır.*
