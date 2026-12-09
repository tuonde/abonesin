# Abonesin: Abonelik Takip

> Gizlilik odaklı, hesap gerektirmeyen, tamamen cihaz içi (**Local-First**) Android abonelik takip uygulaması.  
> **Durum:** Google Play — Yakında · **Web Vitrini:** https://tuonde.github.io/abonesin/

---

## Öne Çıkan Özellikler

- **Local-First & Şifreli Depolama:** Hesap veya kayıt zorunluluğu yok; tüm abonelikler, ödeme geçmişi ve tercihler yalnızca cihazında **SQLCipher (AES-256)** + **Android Keystore** ile şifrelenerek saklanır.
- **Sıfır Telemetri & Minimum İzin:** Analitik, reklam, SMS okuma, bildirim dinleme veya banka bağlantısı istemez. Google Play Data Safety *"Veri toplanmıyor ve üçüncü taraflarla paylaşılmıyor"* ilkesiyle tasarlanmıştır.
- **61 Servislik Türkiye Kataloğu:** Popüler dijital platformlar, yapay zekâ araçları, bulut servisleri, oyun abonelikleri ve ev interneti/fatura sağlayıcılarını içeren çevrimdışı başlangıç kataloğu + anonim HTTPS/ETag fiyat güncellemesi.
- **Ortak Plan Bölme & Kuruş Hassasiyeti:** Aile veya ortak planlarda kişi başı kendi payını tam sayı kuruş hassasiyetiyle hesaplar; kart numarası/CVV istemeden kart etiketi bazlı harcama analizi sunar.
- **Ödeme Onayı, Zam Yakalayıcı & Ücretsiz Deneme Uyarıları:** "Bu ay ödenenler / kalanlar" ayrımı, ödeme günü onay akışı ve ücretsiz denemeler için bağımsız saatli yüksek öncelikli yerel bildirimler.
- **Biyometrik Kilit & Kalıcı Veri Silme:** Parmak izi / yüz tanıma / cihaz kilidi, son uygulamalarda ekran gizleme (`FLAG_SECURE`), çevrimdışı KVKK/yasal metinler ve tek tuşla tüm verileri + şifreleme anahtarını kalıcı olarak silme.

---

## Gizlilik ve Güvenlik Mimarisi

| Katman | Yaklaşım |
|---|---|
| **Yerel Veritabanı** | SQLCipher (AES-256), 256-bit anahtar Android Keystore içinde (`allowBackup="false"`) |
| **Ağ Trafiği** | Yalnızca isteğe bağlı anonim HTTPS statik katalog (`cleartextTrafficPermitted="false"`) |
| **Kişisel Veri / Hesap** | Toplanmaz, sunucuya gönderilmez, üçüncü taraflarla paylaşılmaz |
| **Üçüncü Parti Markalar** | Yalnızca dürüst tanımlama amaçlı metin ve tipografik monogram rozetleri (tescilli logo kullanılmaz) |

---

## Canlı Bağlantılar

- **Ürün Vitrini:** https://tuonde.github.io/abonesin/
- **Gizlilik Politikası ve KVKK Aydınlatma Metni:** https://tuonde.github.io/abonesin/privacy-policy.html
- **Statik Katalog Manifesti (v1):** https://tuonde.github.io/abonesin/catalog/v1/manifest.json
- **Türkiye Marka Kataloğu (v1):** https://tuonde.github.io/abonesin/catalog/v1/catalog_tr.json

---

## Geri Bildirim, Hata ve Fiyat Bildirimi

Katalogdaki bir servisin güncel Türkiye fiyatında değişiklik fark ettiyseniz, yeni servis öneriniz varsa veya uygulama ile ilgili hata bildirmek istiyorsanız:

- Bu repo üzerinden **GitHub Issues** açabilir,
- Veya doğrudan **destek.abonesin@gmail.com** adresine e-posta gönderebilirsiniz.

---

*Geliştirici: **Tunahan Onursal Demiral** · Bu repo yalnızca Abonesin'in açık ürün vitrinini, gizlilik politikasını ve anonim statik katalog verilerini barındırır.*
