# Maç hatırlatma bildirimleri (OneSignal)

Nasıl çalışır: aynı gün aynı saatte başlayan maçlar bir grup sayılır (örneğin 20:45 maçları).
Her grup için ilk düdükten 1,5 saat önce, hatırlatmayı açmış herkese tek bir bildirim gider:

> ⏰ 20:45 maçları 1,5 saat sonra başlıyor
> 8 maç (Galatasaray - Feyenoord dahil) · Tahminler 30 dk sonra kilitleniyor, eksiklerini tamamla!

## 1. OneSignal hesabı (telefondan da yapılabilir)

1. **onesignal.com** adresinde ücretsiz hesap aç.
2. **New App/Website** de. İsim olarak `UCL Tahmin` yaz, platform olarak **Web** seç.
3. **Typical Site** seç ve şunları gir:
   - Site Name: `UCL Tahmin`
   - Site URL: `https://yagizbaytas-ctrl.github.io`
   - *Auto Resubscribe* açık olsun. İstersen ikon da yükle.
4. **Advanced** / **Service Worker** ayarlarında *Customize service worker paths* seçeneğini aç ve şunları gir:
   - Path to service worker files: `/ucl-tahmin/`
   - Service worker registration scope: `/ucl-tahmin/`
5. **Save** de. Kod parçası gösterirse **atla**, çünkü kod hazır.
6. **Settings → Keys & IDs** sayfasından iki bilgi al:
   - **App ID**: Bunu Claude'a gönder. Gizli değil, `config.js` dosyasına girecek.
   - **REST API Key**: **Add Key** ile oluştur. Bu **gizli**, kimseyle paylaşma; sadece 2. adımda Apps Script'e gireceksin.

## 2. Apps Script (bilgisayardan)

1. `Code.gs` dosyasını yeni sürümle değiştir, `Index` dosyasını yeni `index.html` ile değiştir.
2. **Proje Ayarları (⚙️) → Komut dosyası özellikleri** bölümüne iki satır ekle:
   - `ONESIGNAL_APP_ID` = App ID
   - `ONESIGNAL_REST_KEY` = REST API Key
3. Editörde fonksiyon listesinden **bildirimKur** fonksiyonunu seç ve ▶ **Çalıştır** de.
   - Google yeni bir izin ister (dış servise bağlanma ve zamanlayıcı). **İzin ver** de.
   - Bu, her 10 dakikada bir maç saatlerini kontrol eden zamanlayıcıyı kurar.
4. **Dağıt → Dağıtımları yönet → ✏️ → Yeni sürüm → Dağıt** de.
5. Deneme için **bildirimTest** fonksiyonunu çalıştır. Hatırlatmayı açmış telefonlara "Deneme bildirimi" gelir.

## 3. Telefonda (her arkadaş)

1. Uygulama **ana ekrana eklenmiş olmalı**. iPhone, Safari sekmesindeki sitelere bildirim göndermiyor; iOS 16.4 veya üstü gerekiyor.
2. Ana ekrandaki **UCL Tahmin** simgesinden aç.
3. Tahmin ekranının üstündeki **"Maçlar başlamadan 1,5 saat önce hatırlatma ister misin?"** kutusunda **Aç**'a dokun ve **İzin Ver** de.
4. Sonradan açıp kapatmak için profil menüsündeki (sağ üst avatar) **Maç hatırlatmaları** seçeneğini kullan.

## Bilinmesi gerekenler

- **Bildirimi durdurmak:** Apps Script'te **bildirimKapat** fonksiyonunu çalıştır. Tekrar başlatmak için **bildirimKur** çalıştır.
- **Gönderim kaydı:** Gönderilen her saat grubu `Ayarlar` sayfasına `bildirim.2027-01-20 20:45` gibi bir satırla yazılır. Aynı grup ikinci kez gönderilmez. Bir grubu yeniden göndermek istersen o satırın `deger` hücresini boşalt.
- **Saat değişince:** Admin bir maçın saatini değiştirirse bildirim yeni saate göre gider.
- **Eski link:** Eski Apps Script linkinden açanlara bildirim gitmez. Bu özellik sadece GitHub'daki uygulamada çalışıyor.
