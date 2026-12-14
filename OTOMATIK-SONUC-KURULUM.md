# Otomatik maç sonuçları (football-data.org)

Maç bittikten yaklaşık 2 saat sonra sonuç kendiliğinden tabloya yazılır, puanlar ve sıralama güncellenir.

## 1. Ücretsiz anahtar al
1. https://www.football-data.org/client/register adresine git.
2. Adını ve e-postanı yazıp üye ol ("Free" plan yeterli, Şampiyonlar Ligi dahil).
3. E-postana gelen **API Token**'ı kopyala. Bu anahtarı kimseyle paylaşma.

## 2. Apps Script'e ekle
1. Apps Script'te **Proje Ayarları (⚙️) > Komut dosyası özellikleri > Özellik ekle**.
2. Özellik: `FOOTBALL_DATA_KEY`, Değer: kopyaladığın token. **Kaydet**.

## 3. Yeni Code.gs'yi yapıştır ve kontrol et
1. Code.gs'nin tamamını yenisiyle değiştir, kaydet.
2. Üstteki fonksiyon listesinden **`sonucTest`** seç, **Çalıştır**.
   Yürütme günlüğünde şunu görmelisin: `Eşleşen: 36/36` ve son biten maçlar.
   - "Oyunda olup bulunamayan" diye bir takım yazarsa o satırı bana gönder, eşleştirmeyi düzeltirim.
3. **`otomasyonKur`** seç, **Çalıştır** (bildirim, günlük yedek ve otomatik sonuçları birlikte kurar).
4. **Dağıt > Dağıtımları yönet > ✏️ > Sürüm: Yeni sürüm > Dağıt.**

## Bilmen gerekenler
- Skor **normal süre (90 dk)** skorudur; uzatma ve penaltılar sayılmaz.
  Uzatmalar dahil olsun istersen Code.gs'de `SKOR_TURU = '120'` yap.
- Elle girdiğin bir sonucun üzerine **asla yazılmaz**. Yanlış gelen bir sonucu yönetici panelinden düzeltebilirsin.
- Eleme turlarında **eşleşmeleri (takımları) yine yönetici panelinden** girmen gerekir; sonuçlar sonra otomatik gelir.
- Her otomatik sonuç "Kayitlar" sayfasına `otomatik / football-data.org` olarak yazılır.
- Yönetici panelinin en üstünde son kontrolün özeti görünür.
- Durdurmak için: `sonucKapat` çalıştır.
