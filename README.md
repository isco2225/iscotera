# İscotera Web

[iscotera.com](https://iscotera.com) — İscotera yazılım firmasının kurumsal tanıtım sitesi.

**Teknoloji:** Astro 7 + Tailwind CSS 4, tamamen statik çıktı. Türkçe (varsayılan) + İngilizce (`/en/`).

## Komutlar

| Komut | Açıklama |
| --- | --- |
| `npm run dev` | Geliştirme sunucusu (`localhost:4321`) — taslak içerikler burada görünür |
| `npm run build` | Üretim çıktısı (`dist/`) — taslaklar hariç tutulur |
| `npm run preview` | Üretim çıktısını yerelde önizle |

## Yapı

```
src/
├── components/        # Header, Footer, PagePlaceholder
├── layouts/
│   └── BaseLayout.astro   # SEO (meta, canonical, hreflang, OG, JSON-LD) + iskelet
├── i18n/
│   └── ui.ts          # Dil sözlüğü + sayfa rotalarının TR↔EN eşlemesi
├── data/
│   └── services.ts    # Hizmetlerin tek kaynağı (TR+EN sayfalar buradan üretilir)
├── content/
│   ├── blog/tr|en/    # Blog yazıları (Markdown)
│   └── projects/tr|en/ # Ürünler ve vaka çalışmaları (Markdown)
└── pages/             # TR sayfalar kökte, EN sayfalar en/ altında
```

Ürün sayfasının bölümlerinin tamamı `src/components/ProductPage.astro` içinde;
`/urunler/[slug]` ve `/en/products/[slug]` rotaları bu tek bileşeni çağırır, iki
dil yapı olarak ayrışmasın diye.

## İçerik ekleme

**Blog yazısı:** `src/content/blog/tr/yazi-adi.md` oluştur, frontmatter'ı doldur
(`title`, `description`, `pubDate`), yayınlamak için `draft` satırını kaldır.
Örnek olarak yayındaki herhangi bir yazıya bakın (ör.
`src/content/blog/tr/ozel-yazilim-ne-kadar-surer.md`). Kapak fotoğrafı isteğe bağlı:
dosyayı `src/content/blog/_images/yazi-adi/cover.jpg` olarak koy, frontmatter'a
`cover` ve `coverAlt` yaz; listede küçük, yazıda geniş görünür ve yapılandırılmış
veriye girer. Kaynak ve marka kuralı o klasördeki README'de.

**Ürün / vaka çalışması:** `src/content/projects/tr/urun-adi.md` — aynı akış,
ama frontmatter çok daha dolu. Ürün sayfası şu sırayla render edilir:

> hero → kanıt şeridi → özellikler → anlatı (gövde) → yorumlar → SSS →
> kapanış çağrısı

Ayrı bir ekran görüntüsü galerisi yok: her ekran, anlattığı özelliğin yanında
duruyor. Fiyatın da ayrı bölümü yok; `pricing.label` hero'daki künye rozetinde
görünüyor.

Her bölüm kendi alanından beslenir ve **boş bıraktığınız alanın bölümü hiç
görünmez**. Alanların tek tek ne yaptığı `src/content.config.ts` içindeki şema
yorumlarında yazılı; yayındaki `dernek-asistan.md` / `ibadet-rehberim.md`
dosyaları da dolu birer örnek.

Üç kural içeriği yazarken önemli:

- **`rating` uydurulmaz.** Puan ve değerlendirme sayısı mağazadan bakılıp
  doğrulanmadan yazılmaz. Bu değerler sayfada göründüğü gibi yapılandırılmış
  veriye de girer; gösterilmeyen ya da gerçek olmayan bir puanı bildirmek
  Google tarafında manuel işleme yol açar. Yalnızca düzeni görmek için geçici
  bir değer gerekiyorsa alan adını `placeholderData` listesine yazın: değer
  sayfada görünür ama şemaya girmez ve her derlemede uyarı basılır.
- **`results` ölçülebilir şeyler içindir**, en fazla 3 madde. "iOS + Android"
  bir sonuç değil özelliktir ve yanındaki gerçek sayıları da şüpheli gösterir.
- **Özellikler gövdeye madde madde yazılmaz**, `features` alanına girer. Gövdede
  yalnızca anlatı kalır: neden yaptık, nasıl geliştirdik, bugün neredeyiz.

**Tanıtım videosu:** Ürünün dikey tanıtım videosu `public/media/<urun>/` altına
konur ve frontmatter'a `video: { src, uploadDate }` olarak yazılır. Hero'da
kapağın yerine oynar: kapak poster olarak kalır (ilk boyama değişmez), video
görünür olana kadar indirilmez, sesi kapalı döngüde oynar; hareket azaltma
tercihi olan ziyaretçide kendiliğinden oynamaz, kontroller açılır. Video
sayfada gerçekten oynadığı için VideoObject şemasına da bildirilir. Hedef
boyut: ~540p, 2–6 MB.

**Vitrin rengi:** Ana sayfada ve ürün listesinde her ürün kendi renginde bir
panelde görünür. Renk frontmatter'a `color: "#253e22"` biçiminde yazılır ve
ürünün kendi görsellerinden seçilir. Paneldeki yazılar beyaz olduğu için renk
koyu olmalı: beyazla 7:1'in altında kalan bir renk derlemeyi durdurur. Alan boş
bırakılırsa koyu gri kullanılır. Dikey kapağın arkasında, ürünün ilk dikey
özellik görseli ikinci telefon olarak durur.

**Kurum adı:** Dernek Asistan'ın müşterisi olan kurumun adı projede geçmez
(kullanıcının kararı, 2026-09-23). `client` alanı bu yüzden boş; metin yalnızca
sistemin dernekler tarafından kullanıldığını söyler.

**Mağaza rozetleri:** App Store ve Google Play rozetlerinin resmî görselleri
`public/badges/` altına konur (adresler ve marka kuralları oradaki
`README.md` dosyasında). Dosyalar yokken site bozulmaz, bileşen kendi metin
butonuna düşer; dosyalar konduğunda bir sonraki derlemede rozete geçer.

**Hizmet:** `src/data/services.ts` dosyasına yeni kayıt ekle; TR ve EN sayfaları
otomatik oluşur. Kayıt yalnızca başlık/özet değil, detay sayfasının tamamını
taşır: `intro` paragrafları, `scope` (neler yapıyoruz sütunları), `approach`
(yaklaşım maddeleri), `faq` ve fotoğrafın `imageAlt` metni. SSS gerçek
içeriktir — sayfada göründüğü gibi FAQPage şemasına da girer, uydurma soru
yazılmaz. Liste sayfası her hizmeti fotoğraflı şerit olarak gösterir; yeni
hizmetin fotoğrafı `src/assets/services/<id>.jpg` olarak eklenir (kaynak ve
lisans kuralları o klasördeki README'de).

`draft: true` olan içerikler sadece `npm run dev`'de görünür, yayına çıkmaz.

## Bilinçli kararlar

- **Karanlık mod:** iki durumlu düğme (üstte, dil değiştiricinin yanında). İlk
  ziyarette işletim sistemi tercihine uyar, kullanıcı düğmeye bastığı anda
  seçim tarayıcıya kaydedilir. Renkler `src/styles/global.css` içindeki anlamsal
  token'lardan gelir — sayfalarda artık `bg-white` / `text-neutral-900` gibi
  sabit renk sınıfı **yazılmaz**, `bg-surface` / `text-ink-strong` yazılır.
  Böylece yeni sayfa iki modda da kendiliğinden doğru görünür.
- **Blog menüde:** yazı yayınlanana kadar listede "Henüz yayınlanmış yazı yok"
  mesajı görünür — ilk yazılar öncelikli iş.
- **hreflang:** Her sayfa `BaseLayout`'a `alternate` prop'u ile diğer dildeki
  karşılığını bildirir; blog yazılarının birebir çevirisi olmadığı için yazı
  sayfalarında alternate verilmez.

## Yayına almadan önce (TODO)

### İbadet Rehberim ürün sayfası

Sayfa, ürünü tanıtan bir satış sayfası değil; ürünün kendi sitesi
([ibadetrehberim.com](https://ibadetrehberim.com/)) o işi zaten yapıyor.
Buradaki sayfanın işi, hizmet alacak müşteriye "bunu biz yaptık, nasıl
yaptık" demek. Bu yüzden tüketiciye dönük bölümler (SSS, mağaza yorumları,
dört özelliğin tamamı) bilerek burada değil; kalanlar ölçülebilir sonuç,
anlatı ve iki teknik özellik.

- [x] Yayına alındı (2026-09-25), App Store bağlantısı olmadan: uygulama
      henüz App Store'da değil, sayfada Google Play ve web bağlantıları var.
- [x] App Store bağlantısı eklendi (2026-10-17), iOS sürümü yayına çıkınca.
      Resmî rozet görselleri için `public/badges/README.md`.
- [ ] İsteğe bağlı: Google Play'deki gerçek puan gelince `rating` alanı geri
      eklenebilir (uydurma puan yerine şu an yalnızca indirme sayısı duruyor).

### QR Menü ürün sayfası

Logo webmenu.info'daki 97 px PNG'den vektöre çizildi, kapak Pexels'ten bir
kafe masası fotoğrafı (kaynaklar `src/content/projects/_images/README.md`).

- [ ] İsteğe bağlı: yayındaki bir menünün telefon ekran görüntüleri (dikey,
      DPR 2, müşteri adı görünmeyen) `features[].image` olarak eklenebilir;
      kontrol paneli ekranı eklenecekse yatay ve DPR 2.
- [ ] İsteğe bağlı: webmenu.info'daki müşteri yorumları gerçek ve onaylıysa
      `testimonials` alanına girer; doğrulanmamış yorum şemaya bildirilmez.

### Meydan Sport Club ürün sayfası

Beykoz'daki spor salonu için yaptığımız sitenin vaka sayfası (2026-11-06).
Görseller canlı siteden alınan ekran görüntüleri; ölçüler ve kaynak
`src/content/projects/_images/README.md` dosyasında.

- [ ] İsteğe bağlı: salon sahibinden onaylı, gerçek bir görüş gelirse
      `testimonials` alanına girer.
- [ ] İsteğe bağlı: doğrulanmış bir sonuç (ör. Search Console'dan aylık
      tıklama) gelirse `results` alanına en fazla üç madde olarak girer.
- [ ] Salon ücretleri değişirse ekran görüntüleri aynı ölçülerle yeniden
      çekilir.

### Zübeyir Doğan Mimarlık ürün sayfası

İstanbul'daki mimarlık ofisi için yaptığımız sitenin vaka sayfası
(2026-12-01). Görseller canlı siteden alınan ekran görüntüleri; ölçüler ve
kaynak `src/content/projects/_images/README.md` dosyasında.

- [ ] İsteğe bağlı: ofisten onaylı, gerçek bir görüş gelirse `testimonials`
      alanına girer.
- [ ] İsteğe bağlı: doğrulanmış bir sonuç gelirse `results` alanına en fazla
      üç madde olarak girer.
- [ ] Ofis sitedeki projeleri değiştirirse ekran görüntüleri aynı ölçülerle
      yeniden çekilir.

### Site geneli

- [x] Logo + favicon (İ monogramı: siyah zemin, beyaz gövde, kırmızı nokta)
- [ ] `og:image` sosyal paylaşım görseli
- [x] İletişim sayfası: e-posta, telefon, WhatsApp ve Instagram bilgileri
- [ ] İletişim formu: statik form servisi bağlantısı (ör. Formspree / Cloudflare Worker)
- [x] Vercel'de yayında. Asıl adres `iscotera.com`; `www.iscotera.com` ve
      `iscotera.vercel.app` 308 ile ona yönlenir (2026-09-29)
- [ ] Google Search Console kaydı + sitemap gönderimi
- [ ] Analitik (Plausible / Umami) — geldiğinde çerez/onay konusunu yeniden aç;
      tema tercihi için geçerli olan muafiyet analitiği kapsamıyor
