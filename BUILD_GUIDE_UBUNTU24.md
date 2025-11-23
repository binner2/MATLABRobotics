# MATLABRobotics - Ubuntu 24.04 Derleme ve Çalıştırma Rehberi

## İçindekiler
1. [Gereksinimler](#gereksinimler)
2. [Kurulum Adımları](#kurulum-adımları)
3. [Projenin Çalıştırılması](#projenin-çalıştırılması)
4. [Görselleştirme ile Test](#görselleştirme-ile-test)
5. [Sorun Giderme](#sorun-giderme)

---

## Gereksinimler

### Zorunlu Yazılımlar
- **MATLAB** (R2020a veya üzeri önerilir)
  - Ubuntu 24.04 için MATLAB R2023a veya daha yeni sürüm önerilir
  - Minimum: MATLAB temel sürümü (ek toolbox gerekmez)
- **Xorg veya Wayland** (Grafik sunucusu - genellikle Ubuntu'da varsayılan olarak yüklüdür)

### Sistem Gereksinimleri
- **İşletim Sistemi**: Ubuntu 24.04 LTS (64-bit)
- **RAM**: Minimum 4 GB (8 GB önerilir)
- **Disk Alanı**: 1 GB serbest alan
- **İşlemci**: x86-64 işlemci
- **Grafik**: OpenGL 3.3 destekli GPU (çoğu modern GPU destekler)

### Opsiyonel
- Git (projeyi klonlamak için)
- `build-essential` (geliştirme araçları)

---

## Kurulum Adımları

### Adım 1: Sistem Güncelleme ve Bağımlılıklar

Önce sistemi güncelleyin:
```bash
sudo apt update && sudo apt upgrade -y
```

Gerekli paketleri yükleyin:
```bash
# Git ve temel geliştirme araçları
sudo apt install -y git build-essential

# OpenGL ve grafik kütüphaneleri (MATLAB görselleştirme için)
sudo apt install -y libgl1-mesa-glx libglu1-mesa mesa-utils

# X11 kütüphaneleri (grafik arayüzü için)
sudo apt install -y libx11-6 libxext6 libxrender1 libxtst6 libxi6
```

### Adım 2: MATLAB Kurulumu

#### Seçenek A: Resmi MATLAB Kurulumu (Önerilir)

1. **MATLAB İndir**:
   - [MathWorks web sitesine](https://www.mathworks.com/downloads/) gidin
   - Linux için MATLAB indirin (`.zip` veya installer)

2. **Kurulum**:
```bash
# İndirilen dosyayı çıkart
cd ~/Downloads
unzip matlab_R2024a_glnxa64.zip -d matlab_installer
cd matlab_installer

# Kurulumu başlat (GUI)
sudo ./install

# veya sessiz kurulum (terminal only):
sudo ./install -mode silent -agreeToLicense yes -destinationFolder /usr/local/MATLAB/R2024a
```

3. **PATH'e ekle**:
```bash
# .bashrc dosyasına ekle
echo 'export PATH="/usr/local/MATLAB/R2024a/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# MATLAB çalıştırılabilir mi test et
matlab -batch "version"
```

#### Seçenek B: Octave (Ücretsiz Alternatif - Sınırlı Uyumluluk)

**Not**: Bu proje MATLAB için tasarlanmıştır. GNU Octave bazı scriptlerde çalışabilir ancak tam uyumluluk garanti edilmez.

```bash
sudo apt install -y octave octave-symbolic

# Test
octave --version
```

### Adım 3: Projeyi İndirme

```bash
# Ana dizininize gidin
cd ~

# Projeyi klonla
git clone https://github.com/AtsushiSakai/MATLABRobotics.git
cd MATLABRobotics
```

### Adım 4: MATLAB Yolu Ayarlama

#### Terminal'den MATLAB Başlatma

```bash
# Proje dizininde MATLAB'ı başlat
cd ~/MATLABRobotics
matlab
```

#### MATLAB İçinde Yolu Ayarlama

MATLAB açıldığında:
```matlab
% Ana proje dizinini ve alt klasörleri yola ekle
addpath(genpath(pwd));
savepath;  % Ayarları kaydet

% Yolun eklendiğini doğrula
path
```

---

## Projenin Çalıştırılması

### Temel Kullanım

Bu proje **derleme gerektirmez**. Her MATLAB scripti doğrudan çalıştırılabilir.

#### Terminal'den Doğrudan Çalıştırma

```bash
# Path Planning - A* Algoritması
cd ~/MATLABRobotics/PathPlanning/AStar
matlab -batch "run('AStarSample.m')"

# Localization - Particle Filter
cd ~/MATLABRobotics/Localization/ParticleFilterLocalization
matlab -batch "run('ParticleFilterLocalization.m')"

# SLAM - EKF SLAM
cd ~/MATLABRobotics/SLAM/EKFSLAM
matlab -batch "run('EKFSLAM.m')"
```

#### MATLAB GUI ile Çalıştırma

```bash
# MATLAB'ı aç
cd ~/MATLABRobotics
matlab &
```

MATLAB içinde:
```matlab
% Path Planning - A*
cd PathPlanning/AStar
AStarSample

% Localization - Particle Filter
cd ../../Localization/ParticleFilterLocalization
ParticleFilterLocalization

% SLAM
cd ../../SLAM/EKFSLAM
EKFSLAM
```

### Toplu Test Script'i

Tüm algoritmaları sırayla test etmek için:

```bash
cat > ~/MATLABRobotics/test_all.m << 'EOF'
% Test all main algorithms
fprintf('=== MATLABRobotics Test Suite ===\n\n');

try
    fprintf('Test 1: K-means Clustering...\n');
    cd Clustering/k-means
    kmeansSample
    close all
    fprintf('  ✓ Başarılı\n\n');
catch ME
    fprintf('  ✗ Hata: %s\n\n', ME.message);
end

try
    fprintf('Test 2: A* Path Planning...\n');
    cd ../../PathPlanning/AStar
    AStarSample
    close all
    fprintf('  ✓ Başarılı\n\n');
catch ME
    fprintf('  ✗ Hata: %s\n\n', ME.message);
end

try
    fprintf('Test 3: Dijkstra Path Planning...\n');
    cd ../Dijkstra
    DijkstraSample
    close all
    fprintf('  ✓ Başarılı\n\n');
catch ME
    fprintf('  ✗ Hata: %s\n\n', ME.message);
end

try
    fprintf('Test 4: Particle Filter Localization...\n');
    cd ../../Localization/ParticleFilterLocalization
    ParticleFilterLocalization
    close all
    fprintf('  ✓ Başarılı\n\n');
catch ME
    fprintf('  ✗ Hata: %s\n\n', ME.message);
end

try
    fprintf('Test 5: EKF SLAM...\n');
    cd ../../SLAM/EKFSLAM
    EKFSLAM
    close all
    fprintf('  ✓ Başarılı\n\n');
catch ME
    fprintf('  ✗ Hata: %s\n\n', ME.message);
end

cd ../..
fprintf('=== Test Tamamlandı ===\n');
EOF

# Test script'ini çalıştır
cd ~/MATLABRobotics
matlab -batch "run('test_all.m')"
```

---

## Görselleştirme ile Test

### X11 Display Kontrolü

Görselleştirme için X11 display'in çalıştığından emin olun:

```bash
# Display değişkenini kontrol et
echo $DISPLAY  # Çıktı: :0 veya :1 gibi olmalı

# X server çalışıyor mu?
xdpyinfo | grep "number of screens"

# OpenGL çalışıyor mu?
glxinfo | grep "OpenGL version"
```

### SSH Üzerinden Görselleştirme (Uzak Sunucu)

Uzak Ubuntu sunucuda çalışıyorsanız:

```bash
# SSH ile X11 forwarding kullan
ssh -X kullaniciadi@sunucu_ip

# veya daha güvenli:
ssh -Y kullaniciadi@sunucu_ip

# MATLAB'ı başlat
cd ~/MATLABRobotics
matlab
```

### Başsız (Headless) Mod için Xvfb

GUI olmadan (sunucularda) çalıştırma:

```bash
# Xvfb kur
sudo apt install -y xvfb

# Sanal display oluştur ve MATLAB çalıştır
xvfb-run -a matlab -batch "cd ~/MATLABRobotics/PathPlanning/AStar; AStarSample"

# Animasyonları video olarak kaydet (script içinde movie2avi kullanarak)
```

### Görselleştirme Testi

#### Test 1: Basit Grafik Testi

```bash
cd ~/MATLABRobotics
matlab -batch "figure; plot(1:10, (1:10).^2); title('Test Plot'); pause(3);"
```

Bir pencere açılıp grafik gösterilmeli.

#### Test 2: A* Path Planning Görselleştirme

```bash
cd ~/MATLABRobotics/PathPlanning/AStar
matlab -batch "AStarSample"
```

**Beklenen Çıktı**:
- Figure penceresi açılır
- Grid ortamı gösterilir (başlangıç, hedef, engeller)
- Algoritma çalışırken keşfedilen düğümler görülür
- En kısa yol mavi çizgi ile çizilir
- Animasyon akıcı çalışır (25+ FPS)

#### Test 3: Particle Filter - Gelişmiş Animasyon

```bash
cd ~/MATLABRobotics/Localization/ParticleFilterLocalization
matlab -batch "ParticleFilterLocalization"
```

**Beklenen Çıktı**:
- Robot hareketi animasyonu
- Partiküllerin (kırmızı noktalar) dağılımı
- Landmark'lar ve mesafe ölçümleri
- Gerçek zamanlı konum tahmini güncellemesi
- ~50-100 iterasyon boyunca düzgün çalışma

### Performans Ölçümü

```bash
# Benchmark script oluştur
cat > ~/MATLABRobotics/benchmark.m << 'EOF'
fprintf('=== MATLAB Robotics Performance Benchmark (Ubuntu 24) ===\n\n');

% Test 1: K-means
fprintf('Test 1: K-means Clustering...\n');
cd Clustering/k-means
tic; kmeansSample; t1 = toc; close all;
fprintf('  Süre: %.2f saniye\n\n', t1);

% Test 2: A*
fprintf('Test 2: A* Path Planning...\n');
cd ../../PathPlanning/AStar
tic; AStarSample; t2 = toc; close all;
fprintf('  Süre: %.2f saniye\n\n', t2);

% Test 3: Particle Filter
fprintf('Test 3: Particle Filter Localization...\n');
cd ../../Localization/ParticleFilterLocalization
tic; ParticleFilterLocalization; t3 = toc; close all;
fprintf('  Süre: %.2f saniye\n\n', t3);

cd ../..
total = t1 + t2 + t3;
fprintf('=== Özet ===\n');
fprintf('Toplam süre: %.2f saniye\n', total);

if total < 30
    fprintf('Performans: ★★★★★ Mükemmel!\n');
elseif total < 60
    fprintf('Performans: ★★★★☆ Çok İyi\n');
elseif total < 120
    fprintf('Performans: ★★★☆☆ İyi\n');
else
    fprintf('Performans: ★★☆☆☆ Yavaş (Optimizasyon gerekli)\n');
end
EOF

# Benchmark'ı çalıştır
cd ~/MATLABRobotics
matlab -batch "run('benchmark.m')"
```

---

## Sorun Giderme

### Sık Karşılaşılan Problemler

#### Problem 1: "Display :0 can't be opened" hatası

```bash
# Çözüm 1: DISPLAY değişkenini ayarla
export DISPLAY=:0

# Çözüm 2: xhost ile erişim ver
xhost +local:

# Çözüm 3: Wayland kullanıyorsanız
sudo apt install -y xwayland
export GDK_BACKEND=x11
```

#### Problem 2: OpenGL hatası - "libGL error"

```bash
# Mesa sürücülerini yeniden yükle
sudo apt install --reinstall libgl1-mesa-glx libgl1-mesa-dri

# Nvidia kullanıyorsanız:
sudo apt install -y nvidia-driver-535  # veya daha yeni sürüm
sudo reboot

# AMD kullanıyorsanız:
sudo apt install -y mesa-vulkan-drivers mesa-utils
```

MATLAB içinde:
```matlab
% Yazılım rendering'e geç (yavaş ama kararlı)
opengl software

% veya hardware acceleration:
opengl hardware
```

#### Problem 3: "Undefined function 'normpdf'" hatası

```matlab
% CommonTools'u yola ekle
addpath(genpath('~/MATLABRobotics/CommonTools'));
savepath;
```

#### Problem 4: MATLAB lisans hatası

```bash
# Lisans dosyasını kontrol et
ls -la /usr/local/MATLAB/R2024a/licenses/

# Ağ lisansı kullanıyorsanız:
# /etc/hosts dosyasına lisans sunucusunu ekleyin
sudo nano /etc/hosts
# Örnek: 192.168.1.100  license-server.example.com

# Lisans yöneticisini yeniden başlat
sudo systemctl restart matlab-license-manager  # eğer kuruluysa
```

#### Problem 5: Yavaş görselleştirme / Düşük FPS

```bash
# 1. GPU hızlandırma kontrolü
glxinfo | grep "direct rendering"  # "Yes" olmalı

# 2. MATLAB grafik tercihlerini ayarla
matlab -batch "opengl('save', 'hardware'); preferences"

# 3. Compositor'u geçici olarak kapat (Ubuntu GNOME)
killall -SIGSTOP gnome-shell  # Durdur
# Test yap
killall -SIGCONT gnome-shell  # Devam ettir
```

MATLAB içinde:
```matlab
% drawnow limitrate kullan (daha akıcı animasyon)
set(gcf, 'Renderer', 'opengl');
drawnow limitrate
```

#### Problem 6: "Out of memory" hatası

```bash
# Swap alanını artır
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Kalıcı hale getir
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

MATLAB içinde:
```matlab
% Bellek kullanımını azalt
clear all  % Değişkenleri temizle
close all  % Figüreleri kapat
pack  % Hafızayı defragmente et
```

### Wayland ile Uyumluluk Sorunları

Ubuntu 24.04 varsayılan olarak Wayland kullanır. MATLAB bazı durumlarda Xorg ile daha iyi çalışır:

```bash
# Xorg'a geç (Login ekranında):
# 1. Logout yapın
# 2. Login ekranında kullanıcı adına tıklayın
# 3. Sağ altta dişli simgesine tıklayın
# 4. "Ubuntu on Xorg" seçin
# 5. Giriş yapın

# veya komut satırından Xorg oturumu başlatın
sudo systemctl set-default multi-user.target
sudo reboot
# Login sonrası: startx
```

---

## Octave ile Çalışma (Alternatif)

Bazı basit scriptler GNU Octave ile çalışabilir:

```bash
# Octave kur
sudo apt install -y octave octave-image octave-signal octave-statistics

# Test
cd ~/MATLABRobotics/Clustering/k-means
octave --eval "kmeansSample"
```

**Not**: Tüm scriptler Octave ile uyumlu olmayabilir. MATLAB kullanımı önerilir.

---

## Docker Konteyner İçinde MATLAB (İleri Seviye)

Tam izole edilmiş ortam için:

```bash
# MATLAB Docker image çekme (MathWorks hesabı gerekli)
docker pull mathworks/matlab:r2024a

# Konteyner içinde çalıştırma
docker run -it --rm \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v ~/MATLABRobotics:/workspace \
  mathworks/matlab:r2024a \
  bash

# Konteyner içinde:
cd /workspace
matlab -batch "addpath(genpath(pwd)); cd PathPlanning/AStar; AStarSample"
```

---

## Performans İyileştirme İpuçları

### 1. MATLAB Başlatma Hızlandırma

```bash
# Desktop GUI olmadan başlat (daha hızlı)
matlab -nodesktop -nosplash

# Minimal mod
matlab -nodisplay -batch "script_adi"
```

### 2. Paralel Hesaplama (Opsiyonel)

Eğer Parallel Computing Toolbox varsa:

```matlab
% Paralel pool başlat
parpool('local', 4)  % 4 çekirdek kullan

% Bazı döngüleri parfor ile değiştir (gelişmiş kullanıcılar için)
```

### 3. JIT Optimizasyon

```matlab
% Just-In-Time derleyiciyi ayarla
feature('accel', 'on')
feature('jit', 'on')
```

---

## Başarılı Kurulum Kontrol Listesi

Kurulumun tamamlandığını doğrulamak için:

```bash
cd ~/MATLABRobotics

# 1. MATLAB çalışıyor mu?
matlab -batch "disp('MATLAB çalışıyor ✓')"

# 2. Yol ayarları doğru mu?
matlab -batch "addpath(genpath(pwd)); which('normpdf')"

# 3. Grafik çıktı alınabiliyor mu?
matlab -batch "figure; plot(1:10); saveas(gcf, '/tmp/test.png'); disp('Grafik kaydedildi ✓')"
ls -lh /tmp/test.png

# 4. Örnek algoritma çalışıyor mu?
cd PathPlanning/AStar
matlab -batch "AStarSample"

# Hepsi çalıştıysa: ✅ Kurulum başarılı!
```

---

## Ek Kaynaklar

- **Ubuntu MATLAB Kurulum Kılavuzu**: https://www.mathworks.com/help/install/ug/install-products-with-internet-connection.html
- **Linux Grafik Sorunları**: https://www.mathworks.com/matlabcentral/answers/
- **README**: Algoritma detayları için `README.md` dosyasına bakın
- **PythonRobotics**: https://github.com/AtsushiSakai/PythonRobotics (aktif geliştirme)

---

## Katkıda Bulunma

Bu proje artık aktif olarak sürdürülmemektedir. Yeni özellikler için [PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics) projesine bakın.

---

## Lisans

Bu proje MIT, Modified BSD ve GPL lisanslarının karışımını kullanır. Her dosyanın lisansı dosya başlığında belirtilmiştir.

---

**Son Güncelleme**: 2025
**Platform**: Ubuntu 24.04 LTS (64-bit)
**MATLAB Versiyon**: R2020a+
**Test Edildi**: Ubuntu 24.04 + MATLAB R2024a
