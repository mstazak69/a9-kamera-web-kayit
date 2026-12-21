# a9-kamera-web-kayit
A9 Wi-Fi mini kameradan UDP ile canlı MJPEG görüntü akışı, tarayıcı arayüzü ve otomatik MP4 kayıt aracı (Python)
# A9 Kamera — Canlı Yayın ve Otomatik MP4 Kayıt

Bu proje, A9 Wi-Fi mini kameradan **UDP soketleri** üzerinden canlı MJPEG görüntü akışı alan, dahili bir **Python web sunucusu** ile tarayıcıda canlı önizleme sunan ve kayıtları **FFmpeg** ile otomatik olarak `.mp4` formatına dönüştüren tek dosyalık bir Python uygulamasıdır.

## Özellikler
- **UDP Görüntü Akışı:** Kameradan (`192.168.4.153:8080`) canlı JPEG karelerini yakalar ve FPS/paket istatistiklerini izler.
- **Web Arayüzü (`http://127.0.0.1:8081`):** Parlaklık, kontrast, doygunluk ayarları, 90° döndürme ve tek tıkla fotoğraf çekme (`.jpg`).
- **Video Kayıt & MP4 Dönüşümü:** Tarayıcıdan kayıt başlatıp durdurma; kayıt bitiminde `.avi` dosyasını otomatik olarak `H.264 / yuv420p` `.mp4` formatına çevirme ve web arayüzünden indirme.

## Gereksinimler
- Python 3.8+ (ekstra Python kütüphanesi gerekmez, yalnızca standart kütüphane kullanılır)
- `ffmpeg` (otomatik MP4 dönüştürme için önerilir)
  - Windows: `winget install Gyan.FFmpeg`

## Çalıştırma (Windows PowerShell)
1. Bilgisayarı A9 kameranın Wi-Fi ağına bağlayın.
2. `a9_kamera.py` dosyasını Masaüstüne kaydedin (veya bulunduğunuz klasöre göre yolu değiştirin).
3. PowerShell'i açıp şu komutları çalıştırın:
   ```powershell
   cd $env:USERPROFILE\Desktop
   python a9_kamera.py
