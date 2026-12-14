# iPhone uygulaması kurulumu (GitHub Pages)

Sonuçta herkesin telefonunda kendi simgesiyle, tam ekran açılan bir uygulama olacak.
Veriler aynı Google Tablosunda kalır. Eski Apps Script linki de çalışmaya devam eder.

## 1. Apps Script'i güncelle (bir kez)

1. Apps Script'te `Code.gs` içeriğini yeni dosyayla değiştir, `Index` dosyasını da yeni `index.html` ile değiştir.
2. Şunlara tıkla: **Dağıt → Dağıtımları yönet → ✏️ → Sürüm: Yeni sürüm → Dağıt**. Link değişmez.
3. **Web uygulaması URL'sini** kopyala. Sonu `/exec` ile biter.
4. Dağıtım ayarlarını kontrol et: *Şu kullanıcı olarak yürüt: Ben*, *Erişimi olanlar: Herkes*. Ayar "Herkes" değilse iPhone uygulaması veri alamaz.

## 2. GitHub'a yükle

1. github.com'da ücretsiz hesap aç.
2. Sağ üstte **+ → New repository** seç. İsim olarak örneğin `ucl-tahmin` yaz, **Public** seç ve **Create** de.
3. **uploading an existing file** linkine tıkla. Bu klasördeki 7 dosyayı sürükle:
   `index.html`, `config.js`, `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`
   Sonra **Commit changes** de.
4. Depoda `config.js` dosyasını aç ve ✏️ (düzenle) simgesine bas. `BURAYA_EXEC_ADRESINI_YAPISTIR` yazan yere 1. adımda kopyaladığın `/exec` adresini yapıştır, sonra **Commit changes** de.
   ```js
   window.UCL_API_URL = 'https://script.google.com/macros/s/AKfy.../exec';
   ```
5. **Settings → Pages** sayfasında Source olarak **Deploy from a branch** seç, Branch olarak **main** ve **/ (root)** seç, sonra **Save** de.
6. 1–2 dakika içinde adres hazır olur: `https://KULLANICI-ADIN.github.io/ucl-tahmin/`

## 3. iPhone'a ekle (her arkadaş kendisi yapar)

1. Adresi **Safari** ile aç. Chrome'da "Ana Ekrana Ekle" iOS'ta da var ama Safari en sorunsuz olanı.
2. Alttaki **Paylaş** (kare ve ok) simgesine dokun, sonra **Ana Ekrana Ekle** ve **Ekle**.
3. Ana ekranda UCL topu simgesiyle "UCL Tahmin" çıkar. Açınca adres çubuğu olmadan, tam ekran açılır.

Android'de: Chrome'da aç, ⋮ menüsünden **Ana ekrana ekle** de.

## Bilmen gerekenler

- **İlk girişte şifre tekrar sorulur.** Uygulama ayrı bir adreste olduğu için "beni hatırla" bilgisi bir kez yeniden girilir.
- **Sonraki güncellemeler:** `index.html` değişince iki yere koy:
  - Apps Script'teki `Index` dosyasına (ardından Yeni sürüm → Dağıt),
  - GitHub'daki `index.html` dosyasına (dosyayı aç, ✏️ ile tüm içeriği değiştir, Commit).

  `Code.gs` değişirse sadece Apps Script'e koyman ve yeni sürüm dağıtman yeterli; GitHub'a dokunmana gerek yok. `config.js` dosyasına bir daha dokunmazsın.
- **Gizlilik:** Depo herkese açık. İçinde sayfanın kodu ve `/exec` adresi var; bu adresi zaten arkadaşlarınla paylaşıyorsun. Şifreler, tahminler ve admin PIN'i depoda yoktur. Bunlar Google tarafında kalır ve sunucu her işlemde şifre kontrol eder. Başkasının tahminleri yine sadece maç kilitlendikten sonra görünür.
- **Veri gelmiyor görünürse:** `config.js` içindeki adresin `/exec` ile bittiğini ve dağıtımın "Herkes" erişimli olduğunu kontrol et. Uygulamayı kapatıp yeniden açmak da genelde yeter.
