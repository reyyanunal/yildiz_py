# ROS 2 Humble - Kaplumbağayla Yıldız Çizme (`yildiz_py`)

Bu paket, ROS 2 Humble üzerinde Turtlesim kullanarak kaplumbağayı `(3.0, 3.0)` noktasına ve `0°` yönüne götürür, çizime başlamadan önce `/clear` servisi ile ekranı temizler ve `kenar` parametresine göre 5 köşeli yıldız çizer.

## Derleme ve Kurulum

```bash
cd ~/ros2_ws
colcon build --packages-select yildiz_py
source install/setup.bash
```

## Çalıştırma Komutları

**1. Terminal (Turtlesim):**
```bash
ros2 run turtlesim turtlesim_node
```

**2. Terminal (Varsayılan `kenar=4.0` ile çalıştırma):**
```bash
ros2 run yildiz_py yildiz_cizici
```

**2. Terminal (Özel `kenar` parametresi ile çalıştırma):**
```bash
ros2 run yildiz_py yildiz_cizici --ros-args -p kenar:=2.0
```

## Turtlesim Ekran Görüntüleri

### Adım 3 ve Adım 4 (Varsayılan `kenar=4.0` ve Parametre `kenar=2.0`)
![Adım 3 ve 4](adim3ve4.png)

### Bonus (`/clear` Servisi ile Temiz Ekranda Çizim)
![Bonus Clear](bonusadim.png)