# 🧠 Klinik Psikolog Web Sitesi

Denizli'de hizmet veren bir klinik psikolog için sıfırdan tasarlayıp geliştirdiğim profesyonel web sitesi. Hazır tema veya sayfa oluşturucu kullanılmadan, modern web teknolojileri ile tamamen elle kodlanmıştır.

🌐 **Canlı Site:** [denizliklinikpsikolog.com](https://denizliklinikpsikolog.com)

> Bu repo, projenin kaynak kodunu değil, geliştirme sürecini ve özelliklerini sergileyen bir showcase (vitrin) reposudur.

---

## 🎯 Projenin Amacı

Bir klinik psikoloğun dijital dünyada profesyonel ve güvenilir bir şekilde var olabilmesini sağlamak. Site; danışanlara güven veren, bilgiye kolay ulaşılabilen ve yönetimi basit olan bir platform olarak tasarlandı.

Denizli'deki yüz yüze terapi hizmetlerinin yanı sıra, tüm Türkiye ve yurt dışına yönelik online terapi seçeneğini de ön plana çıkaracak biçimde kurgulandı.

---

## 📸 Ekran Görüntüleri

### Ana Sayfa
![Ana Sayfa](screenshots/homepage-desktop.png)

### Hizmetler
![Hizmetler](screenshots/services-page.png)

### Hizmet Detayı
![Hizmet Detayı](screenshots/service-detail.png)

### Blog
![Blog](screenshots/blog-page.png)

### İletişim
![İletişim](screenshots/contact-page.png)

### Admin Paneli — Blog Yönetimi
![Admin Blog](screenshots/admin-blog.png)

---

## ✨ Neler Yaptım?

### 🎨 Tasarım
Bir psikolog web sitesinin ilk anda huzur ve güven vermesi gerektiğine inandım. Renk paleti olarak doğadan ilham alan yumuşak yeşil tonları, krem arka planlar ve zarif tipografi tercih ettim. Her sayfa gereksiz karmaşadan uzak, temiz ve odaklanmış bir deneyim sunacak şekilde tasarlandı. Tüm sayfalar mobil, tablet ve masaüstü cihazlarda kusursuz şekilde çalışıyor.

### 🔧 Admin Paneli
Site sahibinin teknik bilgiye ihtiyaç duymadan içeriklerini yönetebilmesi en büyük önceliğimdi. Filament ile oluşturduğum admin paneli sayesinde blog yazıları, hizmet sayfaları, sıkça sorulan sorular ve gelen mesajlar birkaç tıklamayla yönetilebiliyor.

### 🔒 Sağlık Alanına Uygun Gizlilik ve Mevzuat
Sağlık hizmeti veren bir sitede ziyaretçinin güveni ve yasal uyum, tasarım kadar önemli. Bu yüzden:

- **Danışan yorumu ve başarı iddiası yok.** Türkiye'de sağlık hizmetlerinin tanıtımına ilişkin kurallar göz önünde bulundurularak danışan yorumları ve "mutlu danışan" sayıları siteden kaldırıldı; içerik bilgilendirme odaklı tutuldu.
- **Analitik yalnızca onayla.** Google Analytics, ziyaretçi çerez bildiriminde "Kabul Et" demedikçe hiç yüklenmiyor. Onay verilse bile reklam amaçlı sinyaller (consent mode) kapalı.
- **Harita tıklayınca yükleniyor.** Google Haritalar ziyaretçi "Haritayı göster"e basana kadar sayfaya gömülmüyor; böylece onay olmadan üçüncü tarafa istek gitmiyor.
- **Formda sağlık verisi istenmiyor.** İletişim formu, sağlık durumuyla ilgili ayrıntı yazılmamasını açıkça hatırlatıyor ve KVKK aydınlatma metnine bağlanıyor. E-posta alanı isteğe bağlı.

### 📝 Blog Sistemi
SEO açısından kritik olan blog bölümü, uzmanlık alanındaki bilgilerin danışanlarla ve potansiyel ziyaretçilerle paylaşılmasına olanak tanıyor. Her blog yazısı için özel SEO meta etiketleri, Open Graph bilgileri ve otomatik sitemap entegrasyonu mevcut.

### 📞 İletişim Formu
AJAX tabanlı form sayesinde ziyaretçiler sayfayı terk etmeden mesaj gönderebiliyor. Telefon numarası otomatik formatlanıyor, tüm alanlar hem frontend hem backend tarafında doğrulanıyor. Gelen mesajlar admin paneline düşüyor.

### 🔍 SEO & Performans
Site baştan sona SEO odaklı geliştirildi. Her sayfada benzersiz meta açıklamalar, Schema.org yapılandırılmış verileri, canonical URL'ler ve Open Graph etiketleri bulunuyor. Otomatik sitemap.xml ve robots.txt ile arama motorları siteyi verimli şekilde tarayabiliyor. Google Search Console entegrasyonu tamamlandı.

Performans tarafında görseller WebP formatına dönüştürüldü, Gzip sıkıştırma ve tarayıcı önbellekleme aktif edildi, CSS/JS dosyaları Vite ile küçültülerek optimize edildi.

---

## 🛠️ Kullanılan Teknolojiler

| Alan | Teknoloji |
|------|-----------|
| Backend | Laravel 13, PHP 8.3+ |
| Frontend | Tailwind CSS 4, Alpine.js 3 |
| Admin Panel | Filament 5.5 |
| Veritabanı | MySQL 8 |
| Build Tool | Vite 8 |
| Hosting | Hostinger |
| Versiyon Kontrolü | Git & GitHub |
| SSL | Let's Encrypt |

---

## 📋 Site Sayfaları

- **Ana Sayfa** — Hero section, hizmet tanıtımları, hakkında özet, blog önizleme, SSS
- **Hakkımda** — Psikolog hakkında detaylı bilgi ve kariyer geçmişi
- **Hizmetler** — 6 farklı terapi hizmeti (Bireysel, Çift, Oyun, Çocuk-Ergen, Online, Kaygı-Panik)
- **Blog** — SEO destekli blog yazıları
- **S.S.S** — Sıkça sorulan sorular (accordion yapısında)
- **İletişim** — AJAX form, tıklayınca yüklenen harita, çalışma saatleri, WhatsApp entegrasyonu
- **Gizlilik & KVKK** — Yasal uyumluluk sayfaları

---

## 🔐 Güvenlik Önlemleri

- HTTPS zorunluluğu ve otomatik yönlendirme
- Laravel CSRF koruması
- XSS koruması (Blade auto-escaping)
- SQL injection koruması (Eloquent ORM)
- Güvenlik header'ları (X-Frame-Options, X-XSS-Protection, X-Content-Type-Options)
- Admin panel erişim kontrolü
- KVKK uyumlu veri politikası

---

## 💻 Teknik Detaylar

### Onaya Bağlı Analitik

Analitik betiği sayfaya baştan eklenmiyor; yalnızca ziyaretçi onay verdiğinde yükleniyor.

```js
window.loadAnalytics = function () {
    if (window.analyticsLoaded) return;
    window.analyticsLoaded = true;
    // ... gtag betiği burada eklenir
    gtag('consent', 'default', {
        analytics_storage: 'granted',
        ad_storage: 'denied', ad_user_data: 'denied', ad_personalization: 'denied',
    });
};
if (localStorage.getItem('cookieConsent') === 'accepted') window.loadAnalytics();
```

### SEO Dostu Türkçe Route Yapısı

```php
Route::get('/hizmetler/{slug}', [ServiceController::class, 'show']);
Route::get('/blog/{slug}', [BlogController::class, 'show']);
```

### Global Veri Yönetimi

Header ve footer'ın ihtiyaç duyduğu veriler merkezi bir View Composer ile tüm sayfalara otomatik aktarılıyor.

```php
View::composer(['partials.header', 'partials.footer'], function ($view) {
    $view->with('navServices', Service::where('is_active', true)
        ->orderBy('order')->get());
});
```

---

## 👨‍💻 Geliştirici

**Burak Berk Şama**
Bilgisayar Mühendisi
- GitHub: [@burakberksama](https://github.com/burakberksama)
- LinkedIn: [@burakberksama](https://www.linkedin.com/in/burakberksama/)
- Mail: burakberksama@gmail.com

---

## 📄 Lisans

Bu proje özel kullanım için geliştirilmiştir. Kaynak kodu bu repoda yer almamaktadır. Tüm hakları saklıdır.