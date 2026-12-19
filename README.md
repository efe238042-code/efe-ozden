# Efe Özden – Kişisel Site

## Siteyi güncelleme (token gerekmez)
1. Siteyi aç, en alttan **Sayfayı Düzenle**’ye bas, şifreyi gir.
2. Yazıları, resimleri ve projeleri değiştir. Resimler otomatik küçültülür.
3. **Kaydet ve İndir**’e bas. Bilgisayarına `content.json` dosyası iner.
4. GitHub’da depoya gir, **data** klasörünü aç, **Add file → Upload files** de, indirdiğin `content.json` dosyasını sürükle ve **Commit changes** de. Aynı adlı dosyanın üzerine yazılır.
5. 1-2 dakika sonra site herkes için güncellenir.

İndirmeden sayfayı yenilersen yaptığın düzenlemeler kaybolur.

## Notlar
- **Şifre:** Düzenleme şifresi sadece düzenleme ekranını açar. Gerçek koruma GitHub hesabındır: depoya sadece sen dosya yükleyebilirsin. Şifreyi değiştirmek için `index.html` içindeki `PASS="0902"` kısmını düzenle.
- **Büyük dosyalar (1-2 GB):** Depoda **Releases → Draft a new release** ile dosyayı ekle (dosya başına 2 GB sınırı), indirme adresini kopyala ve düzenleme modunda **Bağlantı ekle** ile oyunlar bölümüne koy.
- **Herkese açık:** Depo public olduğu için yüklediğin her şey görülebilir.
