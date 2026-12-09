# Ref Sport Kasa – Canlı Sürüm Geliştirme Planı

Bu dosya, `ref-sport-kasa.html` demosunu gerçek (canlı) uygulamaya çevirmek için hazırlandı. Demo, ekranların, akışların ve hesap kurallarının **referansıdır**; davranış farkı olursa bu dosya ve demo birlikte okunur.

## 1. Amaç
Ref Sport'un üç şubesinde (Hürriyet, Değirmenaltı, 100. Yıl) günlük gelir/gider girişi, otomatik gün sonu kapanışı ve eğitmen tahsilat raporu. Personel masaüstünde kayıt girer; işletme sahibi telefonda tüm şubeleri canlı izler.

## 2. Roller
- **Personel:** yalnızca atandığı şubeye gelir/gider girer, kendi şubesinin kayıtlarını ve raporlarını görür.
- **Yönetici (işletme sahibi):** tüm şubeler, "Tüm şubeler" toplu rapor (salt okunur), mobil Özet ekranı, Ayarlar, kullanıcı yönetimi.
- **Gün Sonu:** ek olarak ayrı yetki/şifre ister (sunucuda kontrol edilir, ekranda değil).
- Personel adı işlemlere oturumdan otomatik yazılır, elle girilmez.

## 3. Ekranlar (demodaki gibi, Türkçe, siyah-antrasit-sarı)
Günlük Kasa, Gelir Kayıtları, Gider Kayıtları, Gün Sonu, Eğitmen Raporu, Ayarlar (eğitmen/hizmet/paket listeleri, Gün Sonu şifresi). **Özet yalnızca mobilde** (yönetici). Masaüstü öncelikli, telefonda alt menü ve kart görünümü. Şube seçici sağ üstte.

## 4. Veri modeli (öneri)
- `branches`, `profiles` (kullanıcı, rol, şube), `settings_lists` (eğitmen, hizmet, paket)
- `transactions`: tür (gelir/gider), şube, tarih-saat, tutar, gelirde üye/hizmet/paket/eğitmen/ödeme yöntemi (nakit, kart, EFT-havale), giderde tür/ödeme kaynağı (nakit, banka), açıklama, işlemi yapan kullanıcı
- `card_settlements`: kart tahsilatının bankaya geçtiği tarih (bekleyen/geçen)
- `cash_transfers`: kasadan bankaya yatırılan para (ciroya/gidere eklenmez)
- `closings`: şube + tarih, sayılan değerler, farklar, onaylayan, onay zamanı, devreden nakit/banka
- `audit_log`: kim, ne zaman, hangi kaydı, eski ve yeni değer (düzenleme ve silme dahil)
- **Para tutarları kuruş cinsinden tamsayı** saklanır. Saat dilimi Europe/Istanbul.

## 5. Hesap kuralları (kesin)
- Günlük ciro = nakit + kart + EFT/havale tahsilatı.
- Toplam gider = nakit gider + banka gideri.
- Beklenen nakit = açılış nakdi + nakit tahsilat − nakit gider − kasadan bankaya yatırılan.
- Beklenen banka = açılış banka + EFT/havale girişleri + kasadan yatırılan + bankaya fiilen geçen POS − banka giderleri.
- Kart tahsilatı satış gününün cirosuna girer; bankaya geçene kadar "bankaya geçmesi beklenen" görünür; geçtiği günün banka hareketine yazılır, ciroya ikinci kez eklenmez.
- Açılış = önceki günün kapanışı. Onaylı gün varsa sayılan tutar, yoksa hesaplanan beklenen bakiye devreder. İlk açılış bakiyeleri şube başına bir kez elle girilir.
- Sayım ve kontrol: personel Z raporu cirosu, POS kart toplamı, sayılan nakit, fiş/defter gider toplamı ve banka ekstresi bakiyesini girer; sistem hesaplananla farkı gösterir ve kısa kontrol özeti üretir.
- Eğitmen raporu yalnızca tahsilat raporlar (komisyon, yüzde, maaş, hakediş yok). Taksitler tahsil edildiği ayda görünür.

## 6. Güvenlik ve denetim
- Sunucu tarafı kimlik doğrulama, satır bazlı yetki (personel yalnızca kendi şubesi), https.
- Onaylanmış günün kaydı düzenlenirse otomatik işaretlenir, audit_log'a yazılır, Gün Sonu yeniden onay ister.
- Düzenleme geçmişi silinemez. Kayıt silme yalnızca yönetici, silinen kayıt arşivlenir.
- Üye adları kişisel veridir (KVKK): erişim yetkiye bağlı, saklama süresi belirlenecek.
- Günlük otomatik yedek.

## 7. Teknoloji önerisi
- Veritabanı + kimlik + yetki: **Supabase** (Postgres, Auth, Row Level Security).
- Arayüz: demodaki HTML/CSS/JS'in modüler hale getirilmesi (Vite + sade JS veya React). Tasarım aynı kalır.
- Yayın: Vercel, Netlify veya Cloudflare Pages + kendi alan adı. Telefon için PWA (ana ekrana ekle).
- Alternatif: tek sunucuda Node.js + SQLite/Postgres.

## 8. Aşamalar
1. Depo iskeleti, giriş, roller, şubeler.
2. İşlem kayıtları (gelir/gider), listeler, filtreler, düzenleme + audit_log.
3. Gün Sonu: hesap motoru, transfer, kart mutabakatı, kapanış ve devir, PDF/Excel çıktısı, ek şifre.
4. Eğitmen raporu, Ayarlar, mobil Özet, PWA.
5. Otomatik testler: hesap kuralları (özellikle devir ve kart mutabakatı) için birim testleri.
6. Pilot: Hürriyet'te 1–2 hafta mevcut yöntemle paralel; sonra diğer şubeler.

## 9. Başlamadan önce cevaplanacak sorular
- Her şubenin gerçek açılış nakit ve banka bakiyesi ne?
- Kullanıcı listesi: kim hangi şubede, kim yönetici?
- Taksitli ödeme girişi gerekecek mi, nasıl girilecek?
- Onaylı günün kaydı düzenlenebilsin mi, kim düzenleyebilsin?
- Alan adı var mı (ör. kasa.refsport.com)?
- Üye verisi saklama süresi ve KVKK metni kimde?
