# SaaS Production Audit Playbook

[English](README.md) | **Türkçe**

[Full Playbook (EN)](PLAYBOOK.md) · [Tam Kılavuz (TR)](PLAYBOOK.tr.md)

**Next.js + Supabase + Vercel + Merchant of Record (Dodo Payments / Stripe)** tabanlı SaaS projeleri için saha doğrulamalı, 13 bölümlük güvenlik, ödeme, abonelik, AI kalitesi, ücretsiz plan optimizasyonu, WAF/CSP ve SEO/GEO (`llms.txt`) denetim kılavuzudur.

Çoğu kontrol listesi "HTTPS aç ve gizlilik politikası ekle" seviyesinde kalır. Bu kılavuz gerçek canlıya çıkışlarda para kaybettiren, abonelikleri bozan, veri sızdıran, mailleri spam'e düşüren veya AI metinlerini robotik gösteren gerçek production sorunlarına odaklanır.

---

## Kimler İçin Hazırlandı?

| Kitle | Kazanım |
| --- | --- |
| **Solo Founder ve Indie Hacker'lar** | Vercel Hobby + Supabase Free gibi düşük/sıfır maliyetli altyapıda, kurumsal güvenlik ve faturalama disipliniyle global SaaS yayınlamak isteyenler. |
| **Next.js + Supabase + MoR Geliştiricileri** | RLS açıkları, dönem sonu iptal (`cancel-at-period-end`) hataları, iptal sonrası 24 saat bedava kredi sızıntısı, webhook tekrar/sıra dışı olay riskleri, temp-mail kayıtları ve SPF/DKIM/DMARC sorunlarını kapatmak isteyenler. |
| **AI Coding Agent Kullananlar** *(Antigravity, Cursor, Claude Code, Codex)* | `PLAYBOOK.tr.md` dosyasını projesine koyup hazır denetim promptuyla ajanından dosya ve satır referanslı `P0`/`P1`/`P2` açık raporu almak isteyenler. |
| **AI Özellikli SaaS Kuranlar** | LLM maliyetini atomik rezervasyonla kontrol etmek, robotik yapay zeka dilini temizlemek, halüsinasyonu engellemek ve yapay zeka aramalarında (**GEO + `llms.txt`**) görünmek isteyenler. |

---

## Hızlı Başlangıç (30 Saniye)

1. [`PLAYBOOK.tr.md`](PLAYBOOK.tr.md) dosyasını SaaS projenin kök dizinine kopyala.
2. Kullandığın yapay zeka kodlama ajanına şu promptu ver:

```text
Bu projeyi PLAYBOOK.tr.md içindeki tüm maddelere göre tek tek denetle.
Her bölüm için:
1. PASS / PARTIAL / FAIL durumunu dosya ve satır referansıyla raporla.
2. Mevcut güvenlik, ödeme/abonelik, iptal/bitiş, webhook, RLS, WAF/CSP, SEO/GEO ve UX açıklarını öncelik sırasına göre (P0 kritik / P1 önemli / P2 iyileştirme) listele.
3. Önce P0 ve P1 açıkları düzelt, testlerini yaz, build al ve canlı doğrulama kanıtını raporla.
Mevcut diğer projelere, markalara veya veritabanlarına asla dokunma.
```

---

## 13 Bölümün Özeti

| # | Bölüm | Kapsam |
| --- | --- | --- |
| 1 | [Hızlı Kullanım ve Ajan Denetim Promptu](PLAYBOOK.tr.md#1-hızlı-kullanım-ve-ajan-denetim-promptu) | Herhangi bir SaaS reposunu denetleme akışı |
| 2 | [Güvenlik, Enjeksiyon ve Depolama](PLAYBOOK.tr.md#2-güvenlik-enjeksiyon-ve-depolama-sertleştirmesi) | Input sınırları, Zod, XSS/CRLF, magic-byte, SSRF sabitleme, AES-256-GCM, `sensitive` env |
| 3 | [Kimlik Doğrulama, RLS ve Anti-Abuse](PLAYBOOK.tr.md#3-kimlik-doğrulama-rls-ve-anti-abuse) | RLS, atomik `SECURITY DEFINER` RPC, 3 katmanlı $0 temp-mail engeli, admin ve cron |
| 4 | [Ödeme, Abonelik ve İptal (MoR)](PLAYBOOK.tr.md#4-ödeme-abonelik-iptal-ve-merchant-of-record) | Marka izolasyonu, idempotent webhook, paket merdiveni, dönem sonu iptal ve geri açma |
| 5 | [E-posta Altyapısı](PLAYBOOK.tr.md#5-e-posta-altyapısı-resend--supabase-custom-smtp--kullanıcı-smtpimap) | Resend alt alan adı + DMARC, Supabase Custom SMTP, HTML şablonlar, kullanıcı SMTP/IMAP |
| 6 | [AI Hattı, İnsancıl Yazım ve Korumalar](PLAYBOOK.tr.md#6-ai-hattı-insancıl-yazım-ve-maliyethalüsinasyon-koruması) | Kredi rezervasyonu/iadesi, prompt sınırları, metin insancıllaştırma, Sistem-1 + LLM |
| 7 | [Ücretsiz Plan Optimizasyonu](PLAYBOOK.tr.md#7-ücretsiz-plan-optimizasyonu-vercel-hobby--supabase-free) | `pg_cron` + `pg_net` + Vault, saf SQL temizlik, depolama/egress ve ISR cache |
| 8 | [Dönüşüm (CRO) ve Büyüme Mimarisi](PLAYBOOK.tr.md#8-dönüşüm-cro-ve-büyüme-mimarisi) | Gerçek değer gösterimi, veriye dayalı kancalar, şeffaf faturalama, UGC ödülleri |
| 9 | [UI/UX, Responsive ve Görsel Kalite](PLAYBOOK.tr.md#9-uiux-responsive-ve-görsel-kalite-denetimi) | 3 ekran boyutu testi, tablo/kart geçişi, optimistik sayaçlar, temiz navigasyon |
| 10 | [SEO, GEO (AI Arama) ve Analitik](PLAYBOOK.tr.md#10-seo-geo-yapay-zeka-arama-ve-analitik) | Metadata, OG/Twitter, JSON-LD, `/llms.txt`, `/llms-full.txt`, AI bot uyumlu `robots.txt` |
| 11 | [DDoS, Edge WAF ve Güvenlik Başlıkları](PLAYBOOK.tr.md#11-ddos-edge-waf-ve-http-güvenlik-başlıkları) | Hobby WAF kuralları, tarayıcı engelleme, rate limit, CSP ve HSTS |
| 12 | [2027 Küresel Yasal Uyumluluk](PLAYBOOK.tr.md#12-2027-küresel-yasal-uyumluluk) | GDPR/UK GDPR/ABD/KVKK, EU AI Act şeffaflığı, tek tık kalıcı hesap silme |
| 13 | [Deploy Öncesi Kapı ve Canlı Duman Testi](PLAYBOOK.tr.md#13-deploy-öncesi-kapı-ve-canlı-duman-testi-go-live-checklist) | Build kapıları, canlı HTTP/WAF/webhook/auth test matrisi, anahtar rotasyonu |

---

## OcalirLabs Tarafından Hazırlandı

Bu kılavuz, **OcalirLabs** bünyesindeki gerçek canlıya çıkışlar, hata avları ve API doğrulamaları sırasında damıtılmıştır. Gerçek üretim örneklerinden biri [FirstApply](https://tryfirstapply.com) (doğrudan işveren ilan arama, kişiselleştirilmiş ATS özgeçmiş ve kişisel e-posta gönderim platformu) projesidir.

Repoda hiçbir kapalı kaynak kodu, API anahtarı veya ürüne özel iç eşik değeri yer almaz. Tüm tablo/fonksiyon isimleri ve hız limiti önerileri herkesin güvenle kullanabilmesi için genelleştirilmiştir.

---

## Katkı ve Lisans

Pratik ve canlıda doğrulanmış yeni kontrol maddeleri için pull request gönderebilirsin.

[MIT Lisansı](LICENSE) ile paylaşılmıştır. Copyright (c) 2026 OcalirLabs.
