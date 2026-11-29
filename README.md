# Salon Üye Takibi

Spor salonu için üye kaydı, ödeme ve kazanç takvimi, bitiş hatırlatmaları ve Excel aktarımı.

## Önemli: kayıtlar nerede durur?
GitHub yalnızca uygulamayı yayınlar. Üyeler, fotoğraflar ve ödemeler **kullandığınız cihazın içinde** saklanır, GitHub'a gitmez.
- Telefon ve bilgisayar **birbiriyle eşitlenmez**. Kayıtları tek bir ana cihazda girin.
- Başka cihaza taşımak için: Excel ve Ayarlar → Yedek indir, diğer cihazda → Yedekten geri yükle.
- Tarayıcı verilerini temizlerseniz veya uygulamayı silerseniz kayıtlar kaybolabilir. **Düzenli yedek alın.**
- Yedek (.json) ve Excel dosyalarını **asla GitHub'a yüklemeyin**; içlerinde üyelerin kişisel bilgileri vardır.

## Yükleme
1. github.com hesabınıza girin, sağ üstten **+ → New repository**.
2. Bir ad yazın (ör. `salon-takip`), **Public** seçin, **Create repository**.
   (Ücretsiz hesapta GitHub Pages yalnızca Public depoda çalışır.)
3. Açılan sayfada **uploading an existing file** bağlantısına tıklayın.
4. Bu klasördeki dosyaların hepsini sürükleyip bırakın (zip dosyasını değil, içindekileri) ve **Commit changes**.
5. Depoda **Settings → Pages**. "Build and deployment" altında Source: **Deploy from a branch**, Branch: **main**, klasör: **/ (root)**, **Save**.
6. Birkaç dakika (en çok 10 dakika) sonra adresiniz hazır olur: `https://KULLANICIADINIZ.github.io/salon-takip/`

## Telefona uygulama olarak ekleme
- **iPhone (Safari):** adresi açın → Paylaş düğmesi → **Ana Ekrana Ekle**.
- **Android (Chrome):** adresi açın → sağ üstteki ⋮ → **Ana ekrana ekle** veya **Uygulamayı yükle**.

Kayıt girmeye **ana ekrandaki simgeden açtıktan sonra** başlayın (iPhone'da Safari ile ana ekran uygulamasının kayıtları ayrı olabilir).

## Güncelleme
Yeni `index.html` dosyasını aynı depoya yükleyin (Add file → Upload files). Aynı adres kullanıldığı sürece cihazdaki kayıtlar kalır. Güncellemeden önce yine de yedek alın.

## Güvenlik
Adresi bilen herkes boş uygulamayı açabilir ama sizin kayıtlarınızı göremez. Uygulamada şifre yoktur; telefonunuzda ekran kilidi kullanın.
