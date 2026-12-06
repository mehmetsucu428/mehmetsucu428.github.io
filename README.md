# Kişisel site (GitHub Pages + Jekyll)

## Yayına alma

1. GitHub'da **`kullaniciadi.github.io`** adında yeni bir **public** depo oluştur
   (`kullaniciadi` = GitHub kullanıcı adın).
2. Bu klasördeki tüm dosyaları depoya yükle:
   ```bash
   cd site
   git init
   git add .
   git commit -m "İlk sürüm"
   git branch -M main
   git remote add origin https://github.com/KULLANICIADI/KULLANICIADI.github.io.git
   git push -u origin main
   ```
3. Depoda **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   Branch: `main` / `(root)` seç.
4. 1-2 dakika sonra site `https://kullaniciadi.github.io` adresinde açılır.

## İlk yapılacaklar

- `_config.yml` içindeki `email` satırını kendi adresinle değiştir.
- `index.html` ve `en/index.html` içindeki `<!-- ... -->` notlarının olduğu yerleri doldur
  (Hakkımda, Tia Projesi).
- `gizlilik/` ve `en/privacy/` metnini uygulamanın gerçekte ne yaptığına göre kontrol et.

## Yeni yazı ekleme

`_posts` klasörüne dosya ekle:

- Türkçe: `_posts/2027-01-15-yazi-adi.md`
  ```
  ---
  title: "Yazının Başlığı"
  lang: tr
  ---
  Metin buraya (Markdown).
  ```
- İngilizce: `lang: en` ve `permalink: /en/blog/post-name/` ekle.

İki dilde aynı yazı varsa, her birine `alt:` satırıyla diğerinin adresini yaz;
dil düğmesi o sayfaya gider.

## App Store Connect için adresler

- Gizlilik politikası: `https://kullaniciadi.github.io/en/privacy/`
- Destek: `https://kullaniciadi.github.io/en/support/`

## Kendi alan adı (isteğe bağlı)

Settings → Pages → Custom domain kısmına alan adını yaz, alan adı sağlayıcında
GitHub'ın verdiği DNS kayıtlarını ekle.
