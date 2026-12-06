# ÇATI Kurban — Yönetim Paneli

Kurban organizasyonunun dönem, bölge, müşteri, hayvan, hisse satışı, ödeme,
kesim ve et dağıtımı ile rapor/muhasebe süreçlerini yöneten web uygulaması.

- **Canlı adres:** https://ckurban.liveblog365.com/
- **Depo:** `akifgits/yeni-kurban` (özel) — yerel yol: `D:\zeni\ckurban`

## Teknoloji

- **Sunucu:** PHP (PDO + MySQL), derleme adımı yok.
- **İstemci:** Bağımlılıksız (vanilla) JavaScript tek sayfa uygulaması
  (`js/core.js`, `js/views.js`, `js/views2.js`, `js/views3.js`, `js/app.js`) + `css/app.css`.
- **Kimlik:** Bearer oturum anahtarı (yerel depoda `cati_token`), roller:
  `admin`, `muhasebe`, `saha`.
- **TC bilgisi:** Şifreli saklanır (`app/src/Tc.php`), listelerde maskeli görünür.

## Klasör yapısı

| Yol | İçerik |
|---|---|
| `index.html` | Uygulama girişi (JS/CSS sürüm sorguları `?v=` ile yenilenir) |
| `app/api/index.php` | API yönlendiricisi, giriş/çıkış, Genel Bakış özeti |
| `app/api/routes-asama3.php` | Dönem, bölge, müşteri, hayvan, hisse uçları |
| `app/api/routes-asama4.php` | Kesim planı, et dağıtımı, ödeme, makbuz ve ödeme düzeltme |
| `app/api/routes-asama5.php` | Raporlar, muhasebe, QR etiket |
| `app/api/routes-asama6.php` | Kullanıcı yönetimi |
| `app/api/routes-asama7.php` | Panel yapılacaklar listesi ("Sırada Sende") |
| `app/src/*.php` | İş mantığı: `Animals`, `Customers`, `Reports`, `Slaughter`, `Auth`, `Db`, `Config`, `Qr`, `Audit` vb. |
| `app/config/config.php` | Genel ayarlar (**sır yok**) |
| `app/config/config.local.php` | Sırlar (DB, TC anahtarları) — **repoya girmez**, `.gitignore`'lu |
| `js/` · `css/` | Ekran kodları ve stiller |

## Özellikler

- Dönem ve bölge yönetimi; bölgeye göre saha kapsamı.
- Müşteri kayıtları (vekalet ve ticari ileti izinleri, arşivleme).
- Hayvan kayıtları: tür, küpe no, ırk, canlı kilo, kesimhane, alış/satış
  fiyatı, hisse sayısı, durum (Bekliyor/Kesimde/Kesildi/Hasta/Öldü) ve
  **kesim sırası**. Hasta/ölü hayvanlar sıralamada sonda kalır ve hisse
  satılamaz.
- Hisse satışı (kısmi ilk ödeme mümkün), satış iptali.
- Ödeme takibi: tahsilat ekleme, **makbuz önizleme + yazdırma/PDF**,
  makbuzdan **ödeme düzeltme** (tutar/yöntem/açıklama; hisse bakiyesi,
  ödeme durumu ve muhasebe kaydı birlikte güncellenir).
- Kesim planlama ve et dağıtımı aşamaları (kesimhane → … → teslim).
- Raporlar: Genel Bakış, bölge özeti, işlemler, borçlular, ödeme hareketleri.
- Muhasebe: hisse tahsilatı ve hayvan alımı otomatik gelir/gider olarak işlenir.
- QR etiketler: baskıda QR yanında tıklanabilir bağlantı metni de basılır.
  Geçerli biçim **`/?etiket={shareId}`**'dir; eski basılı `/etiket/{id}`
  etiketleri geçersizdir.

## Veritabanı notları

- Sütun ekleme gibi değişiklikler elle (phpMyAdmin) yapılır, kod kendi
  kendine migration çalıştırmaz.
- `kesim_sirasi` sütunu yoksa kod listeyi bozmaz; sıra vermeye çalışan
  kullanıcıya açık hata mesajı gösterilir. Kurulum SQL'i:

  ```sql
  ALTER TABLE animals ADD COLUMN kesim_sirasi DECIMAL(10,2) NULL;

  UPDATE animals a
  JOIN (SELECT id, ROW_NUMBER() OVER (ORDER BY tag_no) * 10 AS rn FROM animals) t ON t.id = a.id
  SET a.kesim_sirasi = t.rn;
  ```

- Eski satış kayıtlarında `paid_amount` tutarsızlığı oluşmuşsa onarım SQL'i
  ayrıca uygulanır (ödenen toplamı `payments` tablosundan yeniden hesaplatır).

## Yerel geliştirme

- Sözdizimi denetimi: `php -l app/src/Animals.php` (değişen her dosyaya).
- JS denetimi: `node --check js/views.js`.
- Çalışan kopya için `app/config/config.local.php` doldurulmalı ve
  erişilebilen bir MySQL olmalı; veritabanı dökümü repoda **yoktur**
  (`.gitignore`'lu `*.sql`).
- JS/CSS değiştirince `index.html` içindeki `?v=` sürüm değerini artır
  (tarayıcı eski dosyayı önbellekten okumasın).

## Yayınlama (FTP)

Alan dışı bilgiler `D:\zeni\GBilgi` klasöründe tutulur (bu repoya girmez):

- `GBilgi/ftp.txt` — FTP adresi/kullanıcısı/şifresi ve yüklenecek dosya eşleşmeleri.
- `GBilgi/yukle.ps1` — listeyi `/htdocs` altına yükler, her dosyayı geri
  indirip SHA-256 özetini karşılaştırır.

```powershell
powershell -ExecutionPolicy Bypass -File D:\zeni\GBilgi\yukle.ps1
```

Şifreler **sohbete ve repoya yazılmaz**. Yeni dosya eklenecekse önce
`ftp.txt`'ye `YERELn`/`ARKA_YOLn` çifti eklenir, `yukle.ps1`'deki liste
genişletilir.

## Testler

1. **Akış testi (fetch tabanlı, bağımlılıksız):**
   `D:\zeni\AAS\site-testleri\ckurban-akis-testi.mjs` — giriş, TEST işaretli
   müşteri/hayvan kaydı, hisse satışı, ödeme, makbuz ve rapor tutarlılıklarını
   dener; sonunda kayıtları siler ve Markdown raporu bırakır. Canlıda
   `CKURBAN_CANLI_TEST=evet` onayı şarttır. Ayrıntı: aynı klasördeki `README.md`.
2. **Tarayıcı pilotu (CodeceptJS):**
   `D:\zeni\Ajanlarim\projeler\ckurban-codeceptjs-pilot\` — gerçek ekran
   tıklamalarıyla akış testi; sahte yerel siteyle doğrulanmıştır, canlı koşu
   şifre dosyasını beklemektedir. Ayrıntı: pilot klasöründeki `README.md`.

## Güvenlik notları

- `config.local.php`, `GBilgi/` ve `*.sql` dosyaları repoya girmez.
- Giriş denemeleri sınırlıdır (10 deneme/10 dk); hesap 5 hatalı denemede
  15 dakika kilitlenir.
- Hassas işlemler `Audit` ile denetim izine yazılır.
- Hata ayrıntıları kullanıcıya gösterilmez (sunucu günlüğüne yazılır).
