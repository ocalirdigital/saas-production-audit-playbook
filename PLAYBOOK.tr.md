# OcalirLabs SaaS Üretim, Güvenlik ve Lansman Denetim Kılavuzu (`PLAYBOOK.tr.md`)

> **Amaç:** Yeni bir SaaS projesi kurarken veya mevcut bir SaaS projesini canlıya almadan önce tek bir güvenlik, ödeme, abonelik, AI maliyeti, e-posta, SEO/GEO, WAF, ücretsiz plan optimizasyonu veya UI/UX açığı bırakmamak için hazırlanmış saha doğrulamalı kontrol listesidir. **OcalirLabs** bünyesindeki gerçek canlıya çıkış ve API doğrulama süreçlerinden ([FirstApply](https://tryfirstapply.com) dahil) damıtılmıştır.

> **Güvenlik Kuralı:** Bu dosyaya asla gerçek API anahtarı, token, şifre, canlı proje ID'si veya kişisel e-posta yazmayın. Her zaman `<DOMAIN>`, `<PROJECT_REF>`, `<TEAM_ID>` ve `ops@yourdomain.com` gibi yer tutucular kullanın.

---

## İçindekiler

1. [Hızlı Kullanım ve Ajan Denetim Promptu](#1-hızlı-kullanım-ve-ajan-denetim-promptu)
2. [Güvenlik, Enjeksiyon ve Depolama Sertleştirmesi](#2-güvenlik-enjeksiyon-ve-depolama-sertleştirmesi)
3. [Kimlik Doğrulama, RLS ve Anti-Abuse](#3-kimlik-doğrulama-rls-ve-anti-abuse)
4. [Ödeme, Abonelik, İptal ve Merchant of Record](#4-ödeme-abonelik-iptal-ve-merchant-of-record)
5. [E-posta Altyapısı (Resend + Supabase Custom SMTP + Kullanıcı SMTP/IMAP)](#5-e-posta-altyapısı-resend--supabase-custom-smtp--kullanıcı-smtpimap)
6. [AI Hattı, İnsancıl Yazım ve Maliyet/Halüsinasyon Koruması](#6-ai-hattı-insancıl-yazım-ve-maliyethalüsinasyon-koruması)
7. [Ücretsiz Plan Optimizasyonu (Vercel Hobby + Supabase Free)](#7-ücretsiz-plan-optimizasyonu-vercel-hobby--supabase-free)
8. [Dönüşüm (CRO) ve Büyüme Mimarisi](#8-dönüşüm-cro-ve-büyüme-mimarisi)
9. [UI/UX, Responsive ve Görsel Kalite Denetimi](#9-uiux-responsive-ve-görsel-kalite-denetimi)
10. [SEO, GEO (Yapay Zeka Arama) ve Analitik](#10-seo-geo-yapay-zeka-arama-ve-analitik)
11. [DDoS, Edge WAF ve HTTP Güvenlik Başlıkları](#11-ddos-edge-waf-ve-http-güvenlik-başlıkları)
12. [2027 Küresel Yasal Uyumluluk](#12-2027-küresel-yasal-uyumluluk)
13. [Deploy Öncesi Kapı ve Canlı Duman Testi (Go-Live Checklist)](#13-deploy-öncesi-kapı-ve-canlı-duman-testi-go-live-checklist)

---

## 1. Hızlı Kullanım ve Ajan Denetim Promptu

Bu dosyayı herhangi bir yeni veya mevcut SaaS projesinin kök dizinine kopyalayıp yapay zeka ajanına şu promptu vermen yeterlidir:

```text
Bu projeyi PLAYBOOK.tr.md içindeki tüm maddelere göre tek tek denetle.
Her bölüm için:
1. PASS / PARTIAL / FAIL durumunu dosya ve satır referansıyla raporla.
2. Mevcut güvenlik, ödeme/abonelik, iptal/bitiş, webhook, RLS, WAF/CSP, SEO/GEO ve UX açıklarını öncelik sırasına göre (P0 kritik / P1 önemli / P2 iyileştirme) listele.
3. Önce P0 ve P1 açıkları düzelt, testlerini yaz, build al ve canlı doğrulama kanıtını raporla.
Mevcut diğer projelere, markalara veya veritabanlarına asla dokunma.
```

---

## 2. Güvenlik, Enjeksiyon ve Depolama Sertleştirmesi

### 2.1 Form, Input ve URL Güvenliği
- [ ] Projedeki **her** `<input>` ve `<textarea>` elemanında açık `maxLength` sınırı var (`0` sınırsız input).
- [ ] Password input bileşenleri varsayılan `maxLength={128}` taşıyor ve ortalanmış göster/gizle göz ikonuna sahip.
- [ ] Her API `POST`/`PATCH` isteği katı `zod` şemasıyla doğrulanıyor (string `min/max`, array `.max(...)`, sayı aralığı, `uuid`).
- [ ] Kullanıcı metinlerinde `<script`, `onerror=`, `javascript:`, `vbscript:`, `data:`, `file:` ve CRLF (`\r\n`) başlık enjeksiyonu sunucu tarafında reddediliyor.
- [ ] Dışarı açılan her link yalnızca `http:` / `https:` şemasına izin veriyor ve `rel="noopener noreferrer nofollow"` kullanıyor.
- [ ] Güvenilmeyen HTML içerikler (ör. harici API'den çekilen açıklamalar) `sanitize-html` ile temizleniyor ve karakter sınırı uygulandıktan sonra açık kalan etiketleri kapatmak için tekrar sanitize ediliyor.
- [ ] CSV/Excel dışa aktarma uçlarında formül enjeksiyonu (`=`, `+`, `-`, `@`, `\t`, `\r` ile başlayan hücrelerin `'` ile etkisizleştirilmesi) yapılıyor.

### 2.2 Dosya Yükleme ve Depolama Güvenliği
- [ ] Uzantıya veya MIME başlığına güvenilmiyor; sunucuda **magic-byte** doğrulaması yapılıyor (PDF `%PDF-`, PNG/JPG/WebP/MP4/WebM imzaları).
- [ ] Office/ZIP bazlı dosyalarda (`.docx` vb.) **ZIP-bomb koruması** (açılmış boyut üst sınırı, dosya sayısı sınırı, beklenen XML varlığı kontrolü) uygulanıyor.
- [ ] Tüm özel dosyalar (CV, üretilen PDF, ham video) private bucket'ta ve `{user_id}/...` yoluyla saklanıyor; `..`, `\` ve `/` path traversal denemeleri reddediliyor.
- [ ] Dosya indirme uçları sahiplik doğrulaması yaptıktan sonra kısa ömürlü imzalı URL veya doğrudan streaming döndürüyor.

### 2.3 Ağ, SSRF ve Kripto Güvenliği
- [ ] Kullanıcının verdiği her dış sunucu/host adresi (SMTP, IMAP, webhook vb.) bağlanmadan önce DNS ile çözülüp özel/lokal IP aralıkları (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`, `172.16.0.0/12`, `192.168.0.0/16`, `::1`, `fc00::/7`) engelleniyor ve **çözümlenen IP'ye sabitleniyor (DNS rebinding koruması)**.
- [ ] Dış TLS bağlantılarında `rejectUnauthorized: true` ve `minVersion: 'TLSv1.2'` zorunlu.
- [ ] Kullanıcı kimlik bilgileri (App Password vb.) veritabanında **AES-256-GCM** ile, key version ve AAD (`user_id`, `account_id`, `secret_kind`) bağlı şekilde şifreleniyor; düz metin asla tarayıcıya veya loglara dönmüyor.
- [ ] Key rotasyonu için script hazır ve aktif key version ortam değişkeninden okunuyor.

### 2.4 Ortam Değişkenleri ve Otomatik Guardrail
- [ ] `NEXT_PUBLIC_*` dışında hiçbir gizli anahtar `'use client'` dosyasında import edilmiyor veya referanslanmıyor.
- [ ] Vercel üzerinde `*_KEY`, `*_SECRET`, `*_SERVICE_ROLE_*` içeren **tüm** sunucu değişkenleri `encrypted` yerine **`sensitive` (yazma-yalnız Secret)** tipinde tanımlandı (panelde sarı uyarı kalmamalı).
- [ ] `.env`, `.env.local`, `.env*.local` hem `.gitignore` hem `.vercelignore` içinde.
- [ ] Her build öncesi otomatik çalışan guardrail scripti yasak kalıpları (`window.alert/confirm/prompt`, yasak stil sınıfları, onaylanmamış modal kütüphaneleri, client secret sızıntısı) yakalıyor.

> **Sık Yapılan Hata:** Vercel üzerinde sunucu anahtarlarını normal `encrypted` olarak eklemek. Çalışır ama panelde sarı üçgen uyarısı bırakır ve okunabilir kalır; her zaman `type: "sensitive"` kullanın.

---

## 3. Kimlik Doğrulama, RLS ve Anti-Abuse

### 3.1 Supabase RLS ve Atomik RPC Kuralları
- [ ] Her kullanıcı tablosunda `ENABLE ROW LEVEL SECURITY` aktif.
- [ ] Kritik yazma tabloları (abonelikler, AI kullanım defteri, e-posta gönderim logları, webhook olay tabloları, şifreli kimlik bilgisi tabloları, sistem uyarı logları) tarayıcıdan **salt-okunur** veya tamamen kapalı; tüm yazmalar sunucu tarafında `service_role` ve atomik Postgres RPC üzerinden yapılıyor.
- [ ] Ayrıcalıklı tüm `SECURITY DEFINER` fonksiyonlarda `SET search_path = public, pg_temp;` tanımlı ve `REVOKE ALL ... FROM PUBLIC, anon, authenticated; GRANT EXECUTE ... TO service_role;` uygulanmış.
- [ ] Eşzamanlı yarış durumlarını (race condition) önlemek için kredi düşümü ve slot rezervasyonunda **tutarlı kilit sırası** (`FOR UPDATE`) ve `idempotency_key` unique kısıtı kullanılıyor.

### 3.2 3 Katmanlı Tek Kullanımlık / Temp-Mail Engeli (`$0` Maliyet)
- [ ] **Katman 1: Domain, Subdomain ve Kalıp Listesi:** En az 150–200 popüler temp-mail domaini (`mailinator`, `yopmail`, `guerrillamail`, `10minutemail`, `temp-mail`, `1secmail`, `trashmail`, `getnada`, `mail.tm`, vb.), alt domainler (`sub.yopmail.com`) ve bariz kalıp kelimeler engelleniyor.
- [ ] **Katman 2: Sunucu MX Kaydı Kontrolü (`/api/auth/check-email`):** Kayıt formu `signUp` çağırmadan önce IP hız sınırlamalı kontrol yapar; yeni domain açıp arkada disposable MX sink kullanan adresleri ve mail kabul etmeyen (`ENOTFOUND` / `ENODATA`) sahte domainleri durdurur.
- [ ] **Katman 3: Atlatılamayan Supabase Auth `Before User Created` Postgres Hook:**
  - Tek kullanımlık domainleri tutan ayrı bir blocklist tablosu (RLS açık, `supabase_auth_admin` için `SELECT` izinli).
  - `public.hook_before_user_created(event jsonb)` fonksiyonu ihlalde `{"error":{"http_code":403,"message":"..."}}`, izin durumunda `'{}'::jsonb` döndürür (`NULL` dönerse GoTrue 500 verir!).
  - `GRANT USAGE ON SCHEMA public TO supabase_auth_admin; GRANT EXECUTE ... TO supabase_auth_admin; REVOKE ... FROM authenticated, anon, public;`.
  - Auth config üzerinde `hook_before_user_created_enabled = true` ve `pg-functions://postgres/public/hook_before_user_created` bağlı.
- [ ] Gerçek kalıcı sağlayıcılar (`gmail.com`, `+` alias dahil, `outlook.com`, `icloud.com`, `yahoo.com`, `proton.me`, `fastmail.com`, `zoho.com`, şirket/üniversite domainleri) yanlışlıkla **engellenmiyor**.

> **Sık Yapılan Hata:** Auth Hook'u açtıktan 100ms sonra test etmek. GoTrue yapılandırmayı yaklaşık 2–3 saniyede yeniden yükler; testi 3 saniye sonra tekrarlayıp `HTTP 403` aldığını doğrulayın ve oluştuysa test kaydını hemen silin.

### 3.3 Admin ve Oturum Akışı
- [ ] `/admin/*` sayfaları ve `/api/admin/*` uçları **çift katmanlı** korunuyor (middleware katmanı ve sunucu tarafında veritabanı admin bayrağı kontrolü).
- [ ] Giriş yapmış kullanıcı `/signup` sayfasına gelirse `/dashboard` (veya `?plan=` varsa `/billing/upgrade?plan=...`) sayfasına yönlendiriliyor.
- [ ] Redirect `next` parametreleri yalnızca tek `/` ile başlayan iç yollara izin veriyor (open-redirect engeli).
- [ ] Cron uçları `crypto.timingSafeEqual` kullanıyor; `CRON_SECRET` eksik veya 16 karakterden kısaysa **fail-closed (`401`)**.
- [ ] Giriş gerektirmeyen önizleme ve hunilerde hem **dayanıklı IP hız sınırı** hem **imzalı `httpOnly` HMAC cookie** kotası birlikte çalışıyor.

---

## 4. Ödeme, Abonelik, İptal ve Merchant of Record

*(Kurallar Dodo Payments, Stripe, Paddle, Lemon Squeezy ve benzeri tüm Merchant of Record servisleri için geçerlidir.)*

### 4.1 Proje ve Marka İzolasyonu (Çoklu SaaS İçin Kritik)
- [ ] Her SaaS ürünü için **ayrı Brand (`brand_id`)**, ayrı ürünler (`product_id`) ve ayrı webhook uç noktası oluşturuluyor; başka projelerin markası, ürünü veya webhook'u asla karıştırılmıyor.
- [ ] Checkout oluşturma isteğinde `brand_id`, `metadata.app` ve `metadata.user_id` gönderiliyor.
- [ ] Canlıya geçmeden önce gerçek bir test checkout oturumu üretilip `HTTP 200` ve geçerli `https://` ödeme URL'si döndüğü doğrulandı *(ödeme çekilmez, oturum kendiliğinden sona erer)*.
- [ ] Canlı webhook uç noktası imzasız `POST` testinde **`HTTP 401`** döndürüyor.

### 4.2 Webhook Dayanıklılığı ve Idempotency
- [ ] Webhook imzası raw body üzerinden HMAC ile doğrulanıyor (`timingSafeEqual` ve timestamp replay penceresi).
- [ ] Olay işlenmeden önce tekil webhook kimliği idempotency olay tablosuna yazılıyor (**insert-before-process**).
- [ ] Zaten `processed` / `ignored` olan olaylar `200 { deduped: true }` döner; eşzamanlı `received` olaylar `503` ile güvenli retry ister; `last_webhook_at`'tan eski zaman damgalı olaylar `ignored` olarak atlanır (**out-of-order koruması**).
- [ ] Tek seferlik geçiş paketi ödemesi (`payment.succeeded`) **yalnızca** `subscription_id IS NULL` olduğunda ve abonelik yenilemesi değilse işlenir.
- [ ] Üyelik yenilemede (`subscription.renewed`) kullanım sayacı sıfırlanır ve `cancel_at_period_end = false`, `cancelled_at = null` temizlenir.

### 4.3 Kademeli Yükseltme Merdiveni (`free`, `trial_pass`, `starter`, `pro`, `max`)
- [ ] Ücretli veya aktif deneme paketi kullanıcısına **asla** tek seferlik deneme paketi tekrar gösterilmez.
- [ ] `starter` kullanıcı yalnızca `pro`/`max`, `pro` kullanıcı yalnızca `max` görür ve paket değişimini **çift çekimi önlemek için** sağlayıcının Billing Portal ekranı üzerinden yapar.
- [ ] **`max` (en üst paket) kullanıcısı sitede sıfır yükseltme teklifi, sıfır upsell banner ve sıfır upgrade menü linki görür.**
- [ ] Checkout API'si tüm hatalı geçişleri `409` koduyla (`SUBSCRIPTION_PAST_DUE`, `ALREADY_ON_MAX`, `PASS_BLOCKED_ON_RECURRING`, `USE_PORTAL_FOR_PLAN_CHANGE`, `USE_PORTAL_FOR_DOWNGRADE`, `PASS_ALREADY_ACTIVE`, `PASS_RATE_LIMITED`) sunucuda reddeder.
- [ ] Tek seferlik deneme paketi suistimal limiti: aktif varken üst üste yığılamaz ve belirli bir zaman penceresinde (ör. 90 günde en fazla 2 kez) sınırlandırılır.
- [ ] Orta seviye abonelere genel "Abone ol" satışı yapılmaz; yalnızca kotanın `%80+` dolması veya özellik sınırına ulaşılması durumunda **bağlamsal** öneri çıkar.
- [ ] Paket düşürmede (`pro`/`max` → `starter`) fazla bağlı hesaplar duraklatılır ve **üst pakete özel özellikler** (ör. otomatik IMAP yanıt takibi) kapatılır.

### 4.4 İptal Etme, Dönem Sonu Erişim ve Geri Devam Etme (Kritik!)
- [ ] **Dönem bitmeden iptal eden kullanıcı asla anında `free`'ye düşürülmez:** `status = 'active'` ve mevcut `plan_tier` korunur, sadece `cancel_at_period_end = true` ve `cancelled_at` yazılır.
- [ ] `current_period_end` tarihine kadar kullanıcı ödediği tüm özellikleri (kalan AI kredisi, içerikler, bağlı e-posta kutuları, yanıt takibi) **%100** kullanmaya devam eder.
- [ ] **Portal'dan yapılan iptaller de senkronlanır:** `subscription.updated` olayında `cancel_at_next_billing_date: true|false` alanı işlenip onay e-postası gönderilir.
- [ ] **Tek tıkla geri devam etme:** Fikrini değiştiren kullanıcı dönem bitmeden **`Resume subscription`** butonuyla `cancel_at_next_billing_date: false` gönderip aboneliğini geri açabilir.
- [ ] **24 saat bedava sızıntı açığı kapalı:** Kota/kredi Postgres RPC'lerinde:
  - Otomatik yenilenen planlarda webhook gecikmesi için kısa bir tolerans (ör. 24 saat) korunur.
  - **Tek seferlik paketler ve `cancel_at_period_end = true` olan planlar `current_period_end <= now()` olduğu saniye kesilir (0 saniye tolerans).**
- [ ] **Kaçırılan webhook güvencesi:** Zamanlanmış görev süresi dolmuş `cancel_at_period_end = true` abonelikleri otomatik `expired`/`free` yapar, bağlı SMTP hesaplarını durdurur ve otomatik yanıt taramasını kapatır.
- [ ] **Paywall veri sızıntısı yok:** Kilitli önizlemelerde şirket adı, e-posta ve dış URL'ler açıklama metninden sunucu tarafında temizlenir.
- [ ] **Şeffaf faturalama mesajı:** Gizli haftalık çekim yok; tek seferlik geçiş paketi yenilenmez; aylık planlar destek e-postası atmadan tek tıkla iptal edilebilir.

> **Sık Yapılan Hata:** Dönem sonu iptalinde kullanıcıyı yanlışlıkla hemen `status='cancelled'` yapmak (ödediği günü çalar) veya kota RPC'sinde `cancel_at_period_end` kontrolü unuttuğu için iptal sonrası 24 saat fazladan bedava kredi harcatmak.

---

## 5. E-posta Altyapısı (Resend + Supabase Custom SMTP + Kullanıcı SMTP/IMAP)

### 5.1 Resend ve Alan Adı Kurulumu
- [ ] İşlemsel e-postalar için ana alan adı itibarını korumak adına **alt alan adı** (`mail.<domain>`) kullanılır.
- [ ] DNS sağlayıcısında **Auto configure** ile SPF/DKIM/MX kayıtları bağlanır ve **`_dmarc.mail` ile `_dmarc`** TXT kayıtları (`v=DMARC1; p=none;`) eklenir.
- [ ] Resend panelinde **Verify DNS Records** tıklanıp durumun **`Verified`** olduğu doğrulanır (aksi halde `HTTP 403` döner).
- [ ] Uygulama ortam değişkenlerinde yalnızca **Sending-only (kısıtlı)** Resend anahtarı kullanılır.
- [ ] Tüm uygulama uyarı e-postaları `dedupe_key` ile çift gönderimden korunur ve HTML çıktıları `escapeHtml` geçirilir.
- [ ] Resend asla kullanıcıların toplu/soğuk pazarlama veya başvuru e-postalarını göndermek için kullanılmaz (itibar izolasyonu).

### 5.2 Supabase Auth Custom SMTP ve Markalı HTML Şablonlar
- [ ] Supabase ücretsiz dahili SMTP limiti çok düşük olduğu için **Resend Custom SMTP** (`smtp.resend.com:465`, user `resend`, from `noreply@mail.<domain>`) aktif.
- [ ] Tüm 6 Supabase Auth şablonu (Onay, Şifre Sıfırlama, Magic Link, E-posta Değişikliği, Davet, Doğrulama Kodu `{{ .Token }}`) marka logosu (`https://<domain>/brand/...`), açık tema tablo düzeni ve düz URL yedeğiyle özelleştirildi.
- [ ] Onboarding akışına göre `mailer_autoconfirm` bilinçli ayarlandı (hızlı giriş için `true`, zorunlu e-posta onayı için `false`).

### 5.3 Kullanıcı Kişisel SMTP / IMAP Bağlantısı
- [ ] Tek tık sağlayıcı algılama: E-posta domaininden (`gmail`, `fastmail`, `yahoo`, `icloud`) ve şirket domainlerinde **MX kaydı** üzerinden (`Google Workspace`, `Microsoft 365`, `Fastmail`, `iCloud+`) otomatik algılama ve form ön doldurma var.
- [ ] Kişisel `@outlook.com` / `@hotmail.com` / `@live.com` için Basic SMTP Auth kapalı uyarısı ve alternatif sağlayıcı kısayolu gösteriliyor.
- [ ] Kopyalanan App Password'lerdeki boşluklar (`xxxx xxxx xxxx xxxx`) hem istemcide hem sunucuda otomatik siliniyor (`custom` SMTP şifreleri hariç).
- [ ] Warm-up günlük gönderim limitleri, gönderimler arası bekleme aralığı (ör. 8–15 dk), tek alıcı zorunluluğu, `noreply@`/`legal@` trap alıcı engeli ve hata durumunda otomatik **circuit breaker** aktif.
- [ ] Giden kişisel e-postalarda **sıfır takip pikseli** ve **sıfır bulk-mail başlığı** var.
- [ ] İsteğe bağlı IMAP yanıt takibi `readOnly: true` çalışır; ilgisiz mailler ve ham gövde metinleri veritabanına **asla** yazılmaz.

---

## 6. AI Hattı, İnsancıl Yazım ve Maliyet/Halüsinasyon Koruması

### 6.1 Maliyet, Güvenilirlik ve Şema Güvenliği
- [ ] Her AI çağrısı öncesi atomik kredi rezervasyonu yapılır; hata veya timeout durumunda kredi otomatik iade edilir.
- [ ] Ana model ve yedek model (fallback) yapısı ile kesin timeout sınırları aktif.
- [ ] Güvenilmeyen kullanıcı/dış veriler prompt içinde ayırıcı etiketlere (`<TAG>`) alınır ve kapanış etiketleri temizlenir (**prompt injection koruması**).
- [ ] Tüm LLM yanıtları katı `zod` (`.strict()`) şemasıyla doğrulanır; bozuk JSON için sınırlı tek onarım turu vardır.
- [ ] LLM API kredisi düştüğünde operasyon e-posta alarmı gönderilir.

### 6.2 İnsancıl Yazım ve Sıfır AI İzi
- [ ] Tüm promptlarda düz metin kuralı zorunlu: sıfır markdown (`**`, `*`, `` ` ``, `#`, `[text](url)`), sıfır orta çizgi (`—`) / kısa uzun çizgi (`–`), sıfır süslü tırnak, sıfır emoji.
- [ ] Deterministik temizleyici üretilen metinlerden markdown, AI açılış/kapanış kalıntıları (*"Here is..."*, *"I hope this helps!"*), süslü tırnaklar ve orta çizgileri temizler (`user_id` gibi teknik ifadeler ve `- ` maddeleri korunur).
- [ ] Yasaklı AI/kurumsal klişeler (*"delve"*, *"testament"*, *"tapestry"*, *"pivotal"*, *"meticulous"*, *"spearheaded"*, *"leveraged"*, *"results-driven"*, *"I hope this email finds you well"*, *"thrilled to apply"*, *"not just X, but Y"*) ve unutulmuş yer tutucular (`[Company Name]`, `{{Role}}`) otomatik taranır.
- [ ] İlk taslakta klişe, markdown, çizgi veya düşük okunabilirlik çıkarsa doğrulanmış gerçekleri değiştirmeden **tek turluk otomatik insancıllaştırma yeniden yazımı** çalışır.
- [ ] PDF şablonlarında da uzun çizgiler yerine sade `,`, `|` ve `-` ayraçları kullanılır.

### 6.3 Hibrit Sistem-1 (Hızlı Sınıflandırıcı) + Sistem-2 (LLM) Mimarisi
- [ ] Tüm veritabanı satırlarına değil, yalnızca **yüksek değerli anlara** (çıktı denetimi, mail gönderimi öncesi kontrol, yanıt sınıflandırma, yeni şirket/ajans doğrulama) çalıştırılır.
- [ ] Destekleyen sınıflandırıcılarda tek paralel HTTP çağrısında 3 primitif birlikte kullanılır: evet/hayır olasılığı, kategorik seçim ve kalibreli derece.
- [ ] API yanıt şeması gerçek canlı test ile doğrulandı (olasılık alanının dizi mi nesne mi döndüğü kontrol edildi).
- [ ] Ağır halüsinasyon, yanlış şirket adı veya unutulmuş `[Company Name]` gönderimden önce **`400`** ile engellenir.
- [ ] Sınıflandırıcı kapalı veya yavaş kalırsa tüm akışlar kesintisiz fallback'e düşer.
- [ ] **Arayüzde iç marka ve model adları (LLM sağlayıcısı, sınıflandırıcı, veritabanı, ödeme, e-posta API adı) müşteriye asla gösterilmez.**

---

## 7. Ücretsiz Plan Optimizasyonu (Vercel Hobby + Supabase Free)

- [ ] `vercel.json` içinde legacy `"crons"` dizisi **yok** (Hobby planda deploy hatası verir veya günde 1 çalışmayla sınırlar).
- [ ] Tüm `/api/cron/*` uçları hem `GET` hem `POST` kabul ediyor ve **Supabase `pg_cron` + `pg_net` + Supabase Vault** üzerinden çağrılıyor.
- [ ] Günlük DB temizliği (eski kapalı kayıtlar, süresi dolmuş hız sınırı satırları, 90 günlük işlenmiş webhook logları) **doğrudan saf Postgres SQL** cron göreviyle yapılıyor (`0` Vercel çağrısı).
- [ ] DB şişmesini önlemek için dış kaynaklı HTML/metin boyutları kırpılıyor (ör. `16 KB` HTML / `10 KB` text) ve kapanan kayıtlar kısa süre sonra temizleniyor.
- [ ] Depolama/Egress tasarrufu: dosya yükleme boyutu sıkı (ör. video `<= 20 MB`, görsel `<= 2 MB`), onay sonrası ham kopya hemen siliniyor ve videolar tıklayana kadar **`0 byte` yükleyen click-to-play kapak** olarak render ediliyor.
- [ ] Pazarlama sayfaları (`/` , `/pricing`, `/guides`) `revalidate = 300..3600` ile Static/ISR cacheleniyor; oturum bazlı header butonları küçük client bileşeninde çalışıyor.

---

## 8. Dönüşüm (CRO) ve Büyüme Mimarisi

- [ ] Kullanıcı ödeme yapmadan önce **gerçek değeri** (ör. gerçek örnekler, ücretsiz skor veya oluşturucu) görüyor; bulanık karanlık desenler yok.
- [ ] Detay sayfalarında ücretsiz kullanıcıya soyut *"Kilidi aç"* yerine kendi verisine dayalı **gerçek kayıp/fırsat kancası** (ör. *"Skor: 58/100 · Eksik 4 anahtar beceri"*) gösteriliyor *(kullanıcı verisi yoksa asla sahte skor uydurulmuyor)*.
- [ ] Fiyat ve upgrade sayfalarında **canlı ürün istatistikleri** ve *"Gizli haftalık çekim yok · 1 tıkla iptal"* güven rozeti yer alıyor.
- [ ] Çıkış niyeti (exit-intent) bildirimi ekranı kilitlemeyen, oturumda en fazla 1 kez çıkan, giriş yapmış kullanıcıya görünmeyen sade alt şerit olarak tasarlandı.
- [ ] UGC video ödül kurgusu: en az 1 aylık ücretli ödeme şartı, 12 ayda 1 ödül limiti, geri alınabilir yayın izni ve tek tık silme hakkı.

---

## 9. UI/UX, Responsive ve Görsel Kalite Denetimi

- [ ] Her ekran **3 genişlikte** test edildi: Masaüstü (`1440px`), Tablet/dar pencere (`768–1024px`) ve Mobil (`375px`).
- [ ] Geniş tablolar `md:block` yerine **`lg:block`** ve `overflow-x-auto` ile açılıyor; `<1024px` ekranlarda temiz yığılmış kartlara dönüyor.
- [ ] Sayfa başlıkları dar/tablet ekranlarda sağdaki butonların üstüne binmiyor (`lg:flex-row`, `flex-1`, `break-words`).
- [ ] Daraltılmış sol ikon menüsünde uygulamanın **tüm** ana bölümlerine erişilebiliyor.
- [ ] Boş durum (empty state) ekranlarında üst bar ve sayfa içi **çift/tekrarlı CTA butonu** yok.
- [ ] Okunmayan `...` kesmeleri yerine temiz sarmalama veya tam metin görünümü kullanılıyor.
- [ ] Etkileşimli sayaçlar (Favori/Kaydet, Gizle) **0ms optimistik** güncelleniyor ve özel olay ile sekmeler arası anında senkron oluyor; daire içi sayılar tam ortalı (`leading-none`).
- [ ] Gizlenen kayıtlar için mutlaka **"Hidden / Restore"** sekmesi ve tek tık geri alma var.
- [ ] Tasarım sistemine sadakat: tutarlı tema, gereksiz blur katmanları yok, her aksiyon kendi rotasında (karmaşık modal zinciri yok), giriş yapmış kullanıcı ana sayfada `Sign in` yerine `Dashboard →` görüyor.

---

## 10. SEO, GEO (Yapay Zeka Arama) ve Analitik

### 10.1 Teknik SEO ve Arama Motorları
- [ ] Her pazarlama sayfasında benzersiz `title`, `description`, `alternates.canonical`, `openGraph` (`locale`, `url`, `siteName`) ve `twitter` (`summary_large_image`) metadata'sı var.
- [ ] `opengraph-image`, `twitter-image` (1200×630 PNG) ve `manifest.webmanifest` canlı ve `HTTP 200` dönüyor.
- [ ] `sitemap.xml` ana sayfa, fiyatlandırma, karşılaştırma, rehberler dizini, tüm rehber yazıları ve yasal sayfaları doğru `priority` / `changeFrequency` ile listeliyor.
- [ ] Google Search Console doğrulama meta etiketi (`verification.google`) eklendi ve `sitemap.xml` gönderildi.
- [ ] Bing Webmaster Tools'a da bağlandı *(ChatGPT Search görünürlüğü için kritik)*.
- [ ] Schema.org JSON-LD (`Organization`, `WebSite`, `SoftwareApplication` gerçek fiyatlarla, `FAQPage`, `HowTo`, `Article`, `CollectionPage`, `BreadcrumbList`) eklendi; **sahte `AggregateRating` / uydurma yıldız puanı yok**.

### 10.2 GEO (ChatGPT Search, Perplexity, Claude, Gemini)
- [ ] **`/llms.txt`** (özet, canlı istatistikler, şeffaf fiyatlar, ana linkler) ve **`/llms-full.txt`** (tam alıntılanabilir Markdown referansı ve rehber metinleri) `text/markdown; charset=utf-8` ile yayında ve ISR cache'li.
- [ ] **`/robots.txt`** `Googlebot`, `Bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`, `ClaudeBot`, `Google-Extended` ve `Applebot` için genel sayfaları, `/llms.txt` ve `/llms-full.txt`'yi açıkça izinli tutuyor; `/api/`, `/dashboard`, `/admin`, `/settings` vb. özel rotaları engelliyor.
- [ ] Yüksek niyetli **`/compare/<rakip>`** (dürüst karşılaştırma tablosu, kısa doğrudan yanıt kutusu, `FAQPage` JSON-LD) ve **`/guides`** dizin sayfaları yayında ve menü/footer'dan linklenmiş.

### 10.3 Analitik
- [ ] Hafif analitik aracı (ör. `@vercel/analytics`) kurulu ve kök `layout.tsx` içinde `<Analytics />` bağlı. *(Not: Bazı Next.js 15 ve `vitest@3` / `vite@7` kurulumlarında `@vercel/analytics@2.x` optional `@sveltejs/kit` peer çakışması yaratabilir; `1.3.2` sürümü temiz kurulur ve `./next` export eder.)*

---

## 11. DDoS, Edge WAF ve HTTP Güvenlik Başlıkları

- [ ] Otomatik L3/L4/L7 DDoS koruması aktif (Vercel Hobby planda bile ücretsiz).
- [ ] Hobby plandaki **3 ücretsiz Vercel WAF özel edge kuralı** aktif ve doğrulandı:
  1. **Exploit scanner block (`deny` / 403):** `/wp-admin`, `/wp-login.php`, `/xmlrpc.php`, `/.env`, `/.git/config`, `/phpmyadmin`, `/phpinfo.php`.
  2. **Public ve signup pre-check rate limit (ör. `30–60 istek/dk/IP`):** genel önizleme ve e-posta kontrol API'leri.
  3. **Hassas oturumlu API rate limit (ör. `50–100 istek/dk/IP`):** AI üretimi, e-posta gönderimi ve faturalama uçları.
  *(Webhook'lar, cron uçları, `/robots.txt`, `/sitemap.xml`, `/llms.txt` ve SEO/AI botları bu kurallarla engellenmez.)*
- [ ] `next.config.ts` içinde `poweredByHeader: false` ve tüm şu başlıklar canlıda aktif:
  - `Content-Security-Policy` (yalnızca kendi domain, gerekli API/analitik/ödeme hedefleri; `frame-ancestors 'none'`, `object-src 'none'`, `base-uri 'self'`, yalnızca `production`'da `upgrade-insecure-requests`).
  - `Strict-Transport-Security: max-age=63072000`
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Permissions-Policy` (gereksiz sensörler kapalı)

---

## 12. 2027 Küresel Yasal Uyumluluk

- [ ] `/privacy` ve `/terms` sayfaları yasal işletme adı, şehir/ülke ve iletişim e-postası dahil güncel (GDPR, UK GDPR, ABD eyalet gizlilik yasaları, Türkiye KVKK 6698).
- [ ] **EU AI Act şeffaflığı:** AI kullanım amacı açıkça belirtiliyor, verilerin model eğitiminde kullanılmadığı ve otomatik işe alım/uygunluk kararı verilmediği taahhüt ediliyor.
- [ ] **Çerez/izleme şeffaflığı:** Üçüncü taraf reklam/fingerprinting çerezi yok.
- [ ] **Tek tıkla tam hesap silme (`/settings/account/delete`):** Aktif aboneliği iptal eder, DB satırlarını, şifreli kimlik bilgilerini, yüklenen/üretilen dosyaları ve yayınlanmış/ham medya dosyalarını kalıcı siler.

---

## 13. Deploy Öncesi Kapı ve Canlı Duman Testi (Go-Live Checklist)

### 13.1 Zorunlu Yerel Komutlar (Hepsi `EXIT 0` Olmalı)
```bash
npm run check:guardrails
npm run typecheck
npm run lint
npm test
npm run build
```

### 13.2 Canlı Duman Testi Matrisi (`https://<DOMAIN>`)
| Uç Nokta / Kontrol | Beklenen Sonuç |
| --- | --- |
| `GET /api/health` | `HTTP 200` (`status: ok`) |
| `HEAD /` | `HTTP 200` + `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` |
| `GET /` | `HTTP 200` + arama konsolu doğrulama etiketi + `SoftwareApplication` / `FAQPage` / `Organization` JSON-LD |
| `GET https://www.<DOMAIN>/` | `HTTP 308` → apex `<DOMAIN>` |
| `GET /pricing`, `/guides`, `/compare/<rakip>` | `HTTP 200` + `application/ld+json` |
| `GET /robots.txt` | `HTTP 200` (`OAI-SearchBot`, `PerplexityBot`, `/llms.txt` izinli) |
| `GET /sitemap.xml` | `HTTP 200` (`application/xml`, tüm önemli URL'ler dahil) |
| `GET /llms.txt` & `/llms-full.txt` | `HTTP 200` (`text/markdown; charset=utf-8`, canlı istatistikler) |
| `GET /manifest.webmanifest` & `HEAD /opengraph-image` | `HTTP 200` (`application/manifest+json` / `image/png`) |
| `GET /wp-login.php` & `GET /.env` | **`HTTP 403`** (Edge WAF engeli) |
| `POST /api/webhooks/<sağlayıcı>` (imzasız) | **`HTTP 401`** (HMAC imza koruması) |
| `POST /api/cron/<job>` (`Authorization: Bearer <CRON_SECRET>`) | `HTTP 200` JSON |
| `POST /api/auth/check-email` (geçici vs gerçek domain) | `allowed: false` / `allowed: true` |
| Direkt Auth `/auth/v1/signup` (`probe@mailinator.com`) | **`HTTP 403`** (`Before User Created` Postgres Hook) |
| Korumalı API uçları (oturumsuz) | **`HTTP 401`** |
| Canlı işlemsel e-posta (`alerts@mail.<DOMAIN>`) | `HTTP 200` (DNS `Verified` olduktan sonra) |
| Zamanlanmış görevler (`SELECT jobname, active FROM cron.job`) | Tüm görevler `active = true` |

### 13.3 Lansman Sonrası Güvenlik Temizliği
- [ ] Kurulum sırasında sohbet, ekran paylaşımı veya geçici scriptte geçen **tüm** anahtar/token'ları (Vercel Token, Supabase PAT, e-posta API anahtarı vb.) ilgili panellerden yenileyin (rotate) ve Vercel Env Vars, `.env.local` ile Supabase Vault içinde güncelleyin.
- [ ] İlk 24 saat boyunca Firewall Traffic, uygulama logları ve veritabanı loglarını kontrol edip yanlış pozitif engel olmadığını doğrulayın.
- [ ] Yeni proje için bu dosyadaki `PASS` oranını `100%` seviyesine getirmeden ücretli reklam veya yoğun trafik açmayın.
