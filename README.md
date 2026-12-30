# 💳 Kredi Kartı Son Ödeme Takibi

Kredi kartlarının **hesap kesim tarihinden** yola çıkarak **son ödeme tarihlerini** hesaplar.
Son ödeme günü hafta sonuna veya resmî tatile denk geldiğinde — Türkiye'deki banka
uygulamasına göre — otomatik olarak **bir sonraki iş gününe** kaydırır. Böylece tatillerde
ve hafta sonlarında kayan ödeme tarihlerini elle takip etmek zorunda kalmazsın.

## Nasıl çalışır?

```
Son ödeme tarihi = Hesap kesim tarihi + 10 gün
   └─ hafta sonu / resmî tatile denk gelirse → sonraki iş günü
```

- **10 gün** varsayılandır (`kartlar.json` içindeki `varsayilan_odeme_gun_farki`).
  Bir bankan farklıysa o karta `odeme_gun_farki` yazıp değiştirebilirsin.
- Resmî tatiller `tatiller.json` dosyasında tutulur (2026–2027 dolu). Dinî bayram
  tarihleri tahminidir; Diyanet takvimiyle doğrulayıp gerekirse düzelt.

## Kurulum: kartlarını ekle

`kartlar.json` dosyasını aç ve kendi kartlarınla doldur:

```json
{
  "varsayilan_odeme_gun_farki": 10,
  "kartlar": [
    { "id": "garanti-bonus", "ad": "Bonus", "banka": "Garanti", "kesim_gunu": 15 },
    { "id": "yapikredi-world", "ad": "World", "banka": "Yapı Kredi", "kesim_gunu": 26, "odeme_gun_farki": 10 }
  ]
}
```

| Alan | Açıklama |
|------|----------|
| `ad` | Kart adı (takvimde ve tabloda görünür) |
| `banka` | Banka adı |
| `kesim_gunu` | Hesap kesim tarihi — ayın kaçı (1–31). Ay kısa ise otomatik son güne çekilir. |
| `odeme_gun_farki` | Kesimden kaç gün sonra son ödeme (opsiyonel; yoksa varsayılan 10) |

Sonra motoru çalıştır (ek paket gerekmez):

```bash
python3 takip.py
```

Bu; `odemeler.json`, `odemeler.ics` dosyalarını üretir ve aşağıdaki tabloyu günceller.

## Otomatik hatırlatma

`.github/workflows/hatirlatma.yml` her gün (TSİ 07:00) çalışır:

1. Son ödeme tarihlerini yeniden hesaplar, dosyaları ve aşağıdaki tabloyu günceller.
2. Önümüzdeki **3 gün** içinde ödemesi olan kart varsa **"⏰ Yaklaşan ödemeler"**
   başlıklı bir issue açar/günceller — telefonundaki GitHub uygulaması sana bildirim gönderir.
3. Telegram kuruluysa (aşağıya bak) aynı özeti Telegram'dan da gönderir.

## Telegram bildirimi (opsiyonel)

Her sabah yaklaşan ödemeler Telegram'dan da gelebilir. Token repoya **yazılmaz**,
GitHub Secret olarak saklanır. Kurulum:

1. **Bot token'ı** al: Telegram'da [@BotFather](https://t.me/BotFather) → `/newbot`.
2. **chat_id'yi** öğren: botunla bir mesajlaşma başlat, sonra tarayıcıdan
   `https://api.telegram.org/bot<TOKEN>/getUpdates` aç → `chat` → `id` değerini kopyala.
3. Repoda **Settings → Secrets and variables → Actions → New repository secret** ile iki secret ekle:
   - `TELEGRAM_BOT_TOKEN` = bot token'ın
   - `TELEGRAM_CHAT_ID` = chat id'in
4. Bitti. Secret'lar tanımlı değilse bu adım sessizce atlanır; sistem yine çalışır.

> Not: Sunucu (Railway vb.) gerekmez — mesajı GitHub Actions gönderir.

## Mobil web arayüzü (Railway)

Telefondan açıp güncel durumu görebileceğin mobil uyumlu bir sayfa (`app.py`).
Ödemeleri istek anında İstanbul saatiyle canlı hesaplar.

**Railway'e deploy (tek seferlik, ~2 dk):**

1. [railway.app](https://railway.app) → GitHub ile giriş yap.
2. **New Project → Deploy from GitHub repo → `kredi-karti-takip`** seç.
3. Railway `requirements.txt` + `Procfile`'ı otomatik tanır, kurar ve başlatır.
4. Servise **Settings → Networking → Generate Domain** ile bir adres ver.
5. Çıkan adresi telefonda aç; "Ana ekrana ekle" dersen uygulama gibi durur.

Rotalar: `/` (mobil liste), `/odemeler.ics` (takvim), `/api/odemeler` (JSON).

> Yerelde denemek için: `pip install -r requirements.txt && python3 app.py` → http://localhost:8000

## Takvime ekleme (.ics)

`odemeler.ics` dosyasını indirip telefonunun/bilgisayarının takvimine içe aktarabilirsin;
her ödeme, 2 gün önce ve ödeme günü sabahı hatırlatmayla takvimine düşer.

> Not: Canlı **abonelik** (URL ile otomatik güncellenen takvim) için reponun herkese açık
> olması ya da GitHub Pages gerekir. Repo gizliyse en pratik yol, yukarıdaki **otomatik
> hatırlatma issue'sudur**; `.ics` dosyasını ise ara sıra indirip içe aktarabilirsin.

## Yaklaşan Ödemeler

<!-- ODEMELER:BASLANGIC -->
_Son güncelleme: 30 Aralık 2026 Çarşamba_

| Kart | Banka | Kesim tarihi | Son ödeme tarihi | Kalan | Not |
|------|-------|--------------|------------------|:-----:|-----|
| **Paraf** | Halkbank | 30 Aralık 2026 Çarşamba | **4 Ocak 2027 Pazartesi** | 5 gün | — |
| **Wings Business** | Akbank | 27 Aralık 2026 Pazar | **4 Ocak 2027 Pazartesi** | 5 gün | ↪️ 1 Ocak: Yılbaşı; 2 Ocak: hafta sonu (Cumartesi); 3 Ocak: hafta sonu (Pazar) · ℹ️ Akbank kesim tarihini kaydırıyor; son ödeme ayın 1'i baz alınır (hafta sonu/tatilde sonraki iş günü). Ara sıra uygulamadan doğrula. |
| **World** | Yapı Kredi | 22 Aralık 2026 Salı | **4 Ocak 2027 Pazartesi** | 5 gün | ↪️ 1 Ocak: Yılbaşı; 2 Ocak: hafta sonu (Cumartesi); 3 Ocak: hafta sonu (Pazar) |
| **Axess Platinum** | Akbank | 26 Aralık 2026 Cumartesi | **5 Ocak 2027 Salı** | 6 gün | — |
| **Bonus Business** | Garanti BBVA | 7 Ocak 2027 Perşembe | **12 Ocak 2027 Salı** | 13 gün | — |
| **Fix** | QNB | 2 Ocak 2027 Cumartesi | **12 Ocak 2027 Salı** | 13 gün | — |
| **GO** | QNB | 3 Ocak 2027 Pazar | **13 Ocak 2027 Çarşamba** | 14 gün | — |
| **Bonus Dijital** | Garanti BBVA | 6 Ocak 2027 Çarşamba | **18 Ocak 2027 Pazartesi** | 19 gün | ↪️ 16 Ocak: hafta sonu (Cumartesi); 17 Ocak: hafta sonu (Pazar) |
| **Gold** | DenizBank | 7 Ocak 2027 Perşembe | **18 Ocak 2027 Pazartesi** | 19 gün | ↪️ 17 Ocak: hafta sonu (Pazar) |
| **Troy** | İş Bankası | 8 Ocak 2027 Cuma | **18 Ocak 2027 Pazartesi** | 19 gün | — |
| **Enpara** | Enpara (QNB) | 12 Ocak 2027 Salı | **22 Ocak 2027 Cuma** | 23 gün | — |
| **Business** | İş Bankası | 23 Ocak 2027 Cumartesi | **28 Ocak 2027 Perşembe** | 29 gün | — |
| **Wings Business** | Akbank | 27 Ocak 2027 Çarşamba | **1 Şubat 2027 Pazartesi** | 33 gün | ℹ️ Akbank kesim tarihini kaydırıyor; son ödeme ayın 1'i baz alınır (hafta sonu/tatilde sonraki iş günü). Ara sıra uygulamadan doğrula. |
| **World** | Yapı Kredi | 22 Ocak 2027 Cuma | **1 Şubat 2027 Pazartesi** | 33 gün | — |
| **Paraf** | Halkbank | 30 Ocak 2027 Cumartesi | **4 Şubat 2027 Perşembe** | 36 gün | — |
| **Axess Platinum** | Akbank | 26 Ocak 2027 Salı | **5 Şubat 2027 Cuma** | 37 gün | — |
| **Bonus Business** | Garanti BBVA | 7 Şubat 2027 Pazar | **12 Şubat 2027 Cuma** | 44 gün | — |
| **Fix** | QNB | 2 Şubat 2027 Salı | **12 Şubat 2027 Cuma** | 44 gün | — |
| **GO** | QNB | 3 Şubat 2027 Çarşamba | **15 Şubat 2027 Pazartesi** | 47 gün | ↪️ 13 Şubat: hafta sonu (Cumartesi); 14 Şubat: hafta sonu (Pazar) |
| **Bonus Dijital** | Garanti BBVA | 6 Şubat 2027 Cumartesi | **16 Şubat 2027 Salı** | 48 gün | — |
| **Gold** | DenizBank | 7 Şubat 2027 Pazar | **17 Şubat 2027 Çarşamba** | 49 gün | — |
| **Troy** | İş Bankası | 8 Şubat 2027 Pazartesi | **18 Şubat 2027 Perşembe** | 50 gün | — |
| **Enpara** | Enpara (QNB) | 12 Şubat 2027 Cuma | **22 Şubat 2027 Pazartesi** | 54 gün | — |
| **Business** | İş Bankası | 23 Şubat 2027 Salı | **1 Mart 2027 Pazartesi** | 61 gün | ↪️ 28 Şubat: hafta sonu (Pazar) |
| **Wings Business** | Akbank | 24 Şubat 2027 Çarşamba | **1 Mart 2027 Pazartesi** | 61 gün | ℹ️ Akbank kesim tarihini kaydırıyor; son ödeme ayın 1'i baz alınır (hafta sonu/tatilde sonraki iş günü). Ara sıra uygulamadan doğrula. |
| **World** | Yapı Kredi | 22 Şubat 2027 Pazartesi | **4 Mart 2027 Perşembe** | 64 gün | — |
| **Paraf** | Halkbank | 28 Şubat 2027 Pazar | **5 Mart 2027 Cuma** | 65 gün | — |
| **Axess Platinum** | Akbank | 26 Şubat 2027 Cuma | **8 Mart 2027 Pazartesi** | 68 gün | — |
| **Bonus Business** | Garanti BBVA | 7 Mart 2027 Pazar | **15 Mart 2027 Pazartesi** | 75 gün | ↪️ 12 Mart: Ramazan Bayramı 3. gün; 13 Mart: hafta sonu (Cumartesi); 14 Mart: hafta sonu (Pazar) |
| **Fix** | QNB | 2 Mart 2027 Salı | **15 Mart 2027 Pazartesi** | 75 gün | ↪️ 12 Mart: Ramazan Bayramı 3. gün; 13 Mart: hafta sonu (Cumartesi); 14 Mart: hafta sonu (Pazar) |
| **GO** | QNB | 3 Mart 2027 Çarşamba | **15 Mart 2027 Pazartesi** | 75 gün | ↪️ 13 Mart: hafta sonu (Cumartesi); 14 Mart: hafta sonu (Pazar) |
<!-- ODEMELER:BITIS -->
