# MATLABRobotics - Windows 11 Derleme ve Çalıştırma Rehberi

## İçindekiler
1. [Gereksinimler](#gereksinimler)
2. [Kurulum Adımları](#kurulum-adımları)
3. [Projenin Çalıştırılması](#projenin-çalıştırılması)
4. [Görselleştirme ile Test](#görselleştirme-ile-test)
5. [Sorun Giderme](#sorun-giderme)

---

## Gereksinimler

### Zorunlu Yazılımlar
- **MATLAB** (R2016b veya üzeri önerilir)
  - Windows 11 için MATLAB R2021a veya daha yeni sürüm önerilir
  - Minimum: MATLAB temel sürümü (ek toolbox gerekmez)

### Sistem Gereksinimleri
- **İşletim Sistemi**: Windows 11 (64-bit)
- **RAM**: Minimum 4 GB (8 GB önerilir)
- **Disk Alanı**: 500 MB serbest alan
- **İşlemci**: Intel/AMD 64-bit işlemci

### Opsiyonel
- Git for Windows (projeyi klonlamak için)

---

## Kurulum Adımları

### Adım 1: MATLAB Kurulumu

#### MATLAB'ı İndirme ve Kurma
1. [MathWorks web sitesine](https://www.mathworks.com/products/matlab.html) gidin
2. Hesap oluşturun veya giriş yapın
3. MATLAB'ı Windows için indirin
4. İndirilen kurulum dosyasını çalıştırın
5. Kurulum sihirbazını takip edin

**Not**: Öğrenciyseniz, üniversitenizin MATLAB lisansını kullanabilirsiniz.

#### MATLAB Kurulum Doğrulaması
```cmd
# Komut İstemi'nde (Command Prompt):
matlab -batch "version"
```

### Adım 2: Projeyi İndirme

#### Seçenek 1: Git ile Klonlama
```cmd
# Git Bash veya Command Prompt:
cd C:\Users\%USERNAME%\Documents
git clone https://github.com/AtsushiSakai/MATLABRobotics.git
cd MATLABRobotics
```

#### Seçenek 2: ZIP Dosyası İndirme
1. Tarayıcıda şu adrese gidin: https://github.com/AtsushiSakai/MATLABRobotics
2. "Code" > "Download ZIP" butonuna tıklayın
3. ZIP dosyasını `C:\Users\%USERNAME%\Documents\MATLABRobotics` klasörüne çıkartın

### Adım 3: MATLAB Yolu Ayarlama

1. MATLAB'ı açın
2. **Current Folder** panelinde proje dizinine gidin:
   ```
   C:\Users\[KULLANICI_ADINIZ]\Documents\MATLABRobotics
   ```
3. Sağ tıklayıp **"Add to Path" > "Selected Folders and Subfolders"** seçin

**Veya** MATLAB komut satırında:
```matlab
% Ana proje dizinini ve alt klasörleri yola ekle
addpath(genpath('C:\Users\[KULLANICI_ADINIZ]\Documents\MATLABRobotics'));
savepath;  % Ayarları kaydet
```

---

## Projenin Çalıştırılması

### Temel Kullanım

Bu proje **derleme gerektirmez**. Her MATLAB scripti doğrudan çalıştırılabilir.

#### Örnek 1: Path Planning - A* Algoritması
```matlab
% MATLAB Command Window'da:
cd PathPlanning/AStar
AStarSample
```

#### Örnek 2: Localization - Particle Filter
```matlab
cd Localization/ParticleFilterLocalization
ParticleFilterLocalization
```

#### Örnek 3: SLAM - EKF SLAM
```matlab
cd SLAM/EKFSLAM
EKFSLAM
```

### Tüm Algoritmaları Test Etme

```matlab
% Ana dizinde olduğunuzdan emin olun
cd C:\Users\[KULLANICI_ADINIZ]\Documents\MATLABRobotics

% Path Planning algoritmalarını test et
cd PathPlanning/AStar && AStarSample && cd ../..
cd PathPlanning/Dijkstra && DijkstraSample && cd ../..
cd PathPlanning/DynamicWindowApproach && DynamicWindowApproach && cd ../..

% Localization algoritmalarını test et
cd Localization/ExtenedKalmanFilterLocalization && ExtendedKalmanFilterLocalization && cd ../..
cd Localization/ParticleFilterLocalization && ParticleFilterLocalization && cd ../..
```

---

## Görselleştirme ile Test

### Görselleştirmenin Doğrulanması

Tüm algoritmalar gerçek zamanlı görselleştirme içerir. Başarılı çalıştırma şu şekilde görünür:

#### Test 1: A* Path Planning
```matlab
cd PathPlanning/AStar
AStarSample
```

**Beklenen Çıktı**:
- Yeni bir Figure penceresi açılır
- Başlangıç noktası (yeşil), hedef (kırmızı), engeller (siyah) görülür
- Algoritma çalışırken keşfedilen düğümler gösterilir
- En kısa yol mavi çizgi ile çizilir
- Animasyon sorunsuz çalışmalı

#### Test 2: Particle Filter Localization
```matlab
cd Localization/ParticleFilterLocalization
ParticleFilterLocalization
```

**Beklenen Çıktı**:
- Robot hareketi (mavi) ve gerçek konum (siyah noktalı çizgi)
- Partiküller (kırmızı noktalar) robotun etrafında dağılır
- Landmark'lar (x işaretleri) görülür
- Her adımda tahmin edilen konum güncellenir
- Animasyon 50+ frame boyunca düzgün çalışır

#### Test 3: SLAM
```matlab
cd SLAM/EKFSLAM
EKFSLAM
```

**Beklenen Çıktı**:
- Robot hareketi ve harita oluşturma süreci animasyonu
- Landmark'ların keşfi ve haritaya eklenmesi
- Kovaryans ellipsleri (belirsizlik gösterimi)
- Gerçek zamanlı güncellenen harita

### Performans Kontrolü

Görselleştirmenin sorunsuz çalıştığını doğrulama:

```matlab
% Grafik performansını test et
cd Localization/ParticleFilterLocalization

% Çalıştırma süresi ölç
tic
ParticleFilterLocalization
elapsed_time = toc

% Sonuç değerlendirme:
% - elapsed_time < 10 saniye: Çok iyi performans
% - elapsed_time < 30 saniye: Normal performans
% - elapsed_time > 60 saniye: Grafik sürücüsü güncellemesi gerekebilir
fprintf('Toplam çalışma süresi: %.2f saniye\n', elapsed_time);
```

### Grafik Ayarları (İsteğe Bağlı)

Daha hızlı görselleştirme için:

```matlab
% MATLAB tercihlerinde (Preferences > Graphics):
% - Hardware acceleration: ON
% - OpenGL software rendering: OFF (GPU kullan)

% veya script içinde:
opengl hardware  % GPU hızlandırma kullan
set(0, 'DefaultFigureRenderer', 'opengl');
```

---

## Sorun Giderme

### Sık Karşılaşılan Problemler

#### Problem 1: "Undefined function" hatası
```
Undefined function 'normpdf' for input arguments of type 'double'.
```

**Çözüm**:
```matlab
% CommonTools klasörünü yola ekle
addpath(genpath('CommonTools'));
savepath;
```

#### Problem 2: Yavaş görselleştirme
**Çözüm**:
```matlab
% GPU hızlandırma aktif et
opengl hardware

% Veya grafik sürücünüzü güncelleyin:
% 1. Windows Update > Opsiyonel güncellemeler
% 2. Ekran kartı üreticisinin web sitesinden güncel sürücüyü indirin
```

#### Problem 3: Figure penceresi açılmıyor
**Çözüm**:
```matlab
% MATLAB'ı admin olarak çalıştırın
% veya
close all  % Tüm figure'ları kapat
clearvars  % Değişkenleri temizle
% Scripti tekrar çalıştır
```

#### Problem 4: MATLAB lisans hatası
**Çözüm**:
- MATLAB lisansınızın geçerli olduğundan emin olun
- Üniversite lisansı kullanıyorsanız kampüs ağına bağlanın veya VPN kullanın
- MathWorks hesabınızı kontrol edin

### MATLAB Versiyonu Uyumsuzluğu

Eski MATLAB versiyonlarında (R2015b ve öncesi) bazı fonksiyonlar farklı çalışabilir:

```matlab
% MATLAB versiyonunu kontrol et
ver

% R2016a'dan eski ise, bazı scriptleri düzenlemeniz gerekebilir
% Örnek: 'plot' fonksiyonunda 'LineWidth' parametresi eski versiyonlarda olmayabilir
```

---

## Önerilen Çalışma Akışı

### Yeni Başlayanlar İçin

1. **Basit algoritmalarla başlayın**:
   ```matlab
   cd Clustering/k-means
   kmeansSample  % Basit ve hızlı
   ```

2. **Path Planning algoritmalarına geçin**:
   ```matlab
   cd PathPlanning/AStar
   AStarSample
   ```

3. **Localization ve SLAM'e ilerleyin**:
   ```matlab
   cd Localization/ParticleFilterLocalization
   ParticleFilterLocalization
   ```

### İleri Seviye Kullanıcılar İçin

```matlab
% Kendi robotik algoritmalarınızı geliştirirken bu projeyi referans olarak kullanın
% Örnek: Kendi path planning algoritmanız
cd PathPlanning
mkdir MyCustomAlgorithm
cd MyCustomAlgorithm
edit MyAlgorithm.m  % Yeni dosya oluştur ve düzenle
```

---

## Performans Metrikleri

### Başarılı Kurulum Kriterleri

✅ **Görselleştirme Testi Geçti**:
- [ ] A* algoritması sorunsuz çalıştı (< 5 saniye)
- [ ] Particle Filter animasyonu akıcı (25+ FPS)
- [ ] EKF SLAM harita oluşturma başarılı
- [ ] Hiçbir "Undefined function" hatası yok
- [ ] Figure pencereleri düzgün açılıyor

### Benchmark Test

```matlab
% Hızlı performans testi
fprintf('=== MATLAB Robotics Performance Test ===\n');

fprintf('Test 1: K-means Clustering...\n');
cd Clustering/k-means
tic; kmeansSample; t1 = toc; close all;
fprintf('  Tamamlandı: %.2f saniye\n', t1);

fprintf('Test 2: A* Path Planning...\n');
cd ../../PathPlanning/AStar
tic; AStarSample; t2 = toc; close all;
fprintf('  Tamamlandı: %.2f saniye\n', t2);

fprintf('Test 3: Particle Filter...\n');
cd ../../Localization/ParticleFilterLocalization
tic; ParticleFilterLocalization; t3 = toc; close all;
fprintf('  Tamamlandı: %.2f saniye\n', t3);

fprintf('\n=== Özet ===\n');
fprintf('Toplam süre: %.2f saniye\n', t1+t2+t3);
if (t1+t2+t3) < 30
    fprintf('Durum: ✓ Mükemmel performans!\n');
elseif (t1+t2+t3) < 60
    fprintf('Durum: ✓ İyi performans\n');
else
    fprintf('Durum: ⚠ Yavaş - Grafik sürücüsü güncellemesi önerilir\n');
end
```

---

## Ek Kaynaklar

- **README**: Algoritma açıklamaları için `README.md` dosyasına bakın
- **MATLAB Dokümantasyon**: https://www.mathworks.com/help/matlab/
- **Orijinal Python Versiyon**: https://github.com/AtsushiSakai/PythonRobotics (aktif geliştirme)

---

## Lisans

Bu proje MIT, Modified BSD ve GPL lisanslarının karışımını kullanır. Her dosyanın lisansı dosya başlığında belirtilmiştir.

---

**Son Güncelleme**: 2025
**Platform**: Windows 11 (64-bit)
**MATLAB Versiyon**: R2016b+
