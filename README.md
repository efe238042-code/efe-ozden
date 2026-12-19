# Kişisel Site – GitHub Kurulum Rehberi

## 1. Depoyu aç ve dosyaları yükle
1. GitHub’da **New repository** de. Ad olarak `kullaniciadin.github.io` yazarsan site `https://kullaniciadin.github.io` adresinde açılır. Başka bir ad verirsen adres `https://kullaniciadin.github.io/depo-adi` olur. Depo **Public** olsun.
2. Depoda **Add file → Upload files** de. Bu klasördeki `index.html`, `README.md` ve `data` klasörünü (içindeki `content.json` ile) sürükle, **Commit changes** de.

## 2. Siteyi yayınla (GitHub Pages)
**Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.** 1-2 dakika sonra adres hazırdır.

## 3. Kaydetme anahtarı (token) oluştur
1. GitHub’da sağ üst profil resmin → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. **Repository access:** *Only select repositories* → sadece bu depoyu seç.
3. **Permissions → Repository permissions → Contents: Read and write.**
4. Süreyi seç, **Generate token** de ve çıkan anahtarı kopyala (bir daha gösterilmez).

## 4. Düzenle ve kaydet
1. Sitenin altındaki **Sayfayı Düzenle** → şifre (varsayılan `0902`).
2. Yazıları, resimleri, projeleri değiştir.
3. **GitHub’a Kaydet** de. İlk seferde kullanıcı adını, depo adını ve token’ı sorar (kullanıcı adı ve depo adı adresten otomatik dolar). Bunlar sadece senin tarayıcında saklanır.
4. Kayıt, depoya otomatik commit olarak gider. Site 1-2 dakikada güncellenir.

## Önemli notlar
- **Güvenlik:** Düzenleme şifresi sayfanın kodunda durur, gerçek koruma değildir. Asıl koruma token’dır: token olmadan kimse depoya kayıt yapamaz. Token’ı kimseyle paylaşma ve başkasının bilgisayarında girme. Şifreyi değiştirmek için `index.html` içindeki `PASS="0902"` kısmını düzenle.
- **Dosya boyutu:** Siteden yüklenen dosya ve resimler depoya gider (dosya başına yaklaşık 95 MB sınırı vardır). **1-2 GB’lık dosyalar için** depoda **Releases → Draft a new release** ile dosyayı ekle (dosya başına 2 GB’a kadar), indirme adresini kopyala ve düzenleme modunda **Bağlantı ekle** ile oyunlar bölümüne koy. Pages sitesi için önerilen toplam boyut 1 GB civarıdır.
- **Herkese açık:** Depo public olduğu için yüklediğin her şey herkes tarafından görülebilir.
- **Silme:** Sitede bir dosyayı ya da resmi silmek onu sayfadan kaldırır, depodaki kopyası `data/uploads` içinde kalır. İstersen GitHub’dan elle silebilirsin.
- **İlk kayıt:** `content.json` varsayılan içerikle gelir. Düzenleyip kaydedince güncellenir.
