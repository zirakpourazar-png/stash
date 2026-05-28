# Stash 💰

Kişisel harcama takip uygulaması. Progressive Web App (PWA) — ana ekrana eklenebilir, internet olmadan çalışır, veriler cihazda kalır.

## Özellikler

**Bütçe yapısı**
- Mevcut nakit + aylık gelir → toplam bütçe
- Fixed / Variable / Savings olarak üç ana bölüm, her birinin ayrı bütçesi ve progress bar'ı
- Kalan bakiye her zaman üstte görünür

**Limitler**
- Günlük ve haftalık global limit
- Her kategoriye ayrı günlük/haftalık limit
- Limit aşımı kırmızıya döner

**Günlük takip**
- Her gün ayrı satır, tıklayınca o günün harcamaları açılır
- Bugün ve bu hafta ne kadar harcandığı / ne kadar kaldığı anlık

**Kategoriler**
- 15 hazır kategori (Kira, Market, Yakıt, Kafe vb.) Fixed/Variable/Savings altında gruplu gelir
- Kendi kategorini ekleyebilirsin (Carwash, Supplement, ne olursa) — istediğin türe, renge, limite
- Ekle ekranında kategoriler tür başlıkları altında düzenli görünür

**İstatistik**
- Günlük grafik (son 30 gün)
- Haftalık grafik (son 8 hafta)
- Ortalama aktif gün + en yüksek gün

## Kurulum (GitHub Pages)

### 1. Dosyaları yükle
Repo'nun root klasörüne şunları koy:
```
stash/
├── index.html
├── manifest.json
├── sw.js
├── icon-192.png
├── icon-512.png
├── 404.html
├── .gitignore
└── README.md
```
GitHub web UI: repo → `Add file` → `Upload files` → sürükle-bırak → `Commit changes`.

> Not: `stash_preview.html` GitHub'a YÜKLENMEZ — sadece chat içinde önizleme için. Yükleme listesinde yok.

### 2. GitHub Pages'i aç
Repo → `Settings` → `Pages` → Source: `Deploy from a branch` → Branch: `main` / `(root)` → `Save`.

Adres: `https://[kullanıcıadın].github.io/stash/`

### 3. Ana ekrana ekle
- **iPhone:** Safari → Paylaş → Ana Ekrana Ekle
- **Android:** Chrome → ⋮ → Ana ekrana ekle

## Güncelleme yaparken
`sw.js` içindeki `CACHE` versiyonunu artır (`stash-v3` → `stash-v4`). Böylece eski cache temizlenir, kullanıcı yeni versiyonu görür. HTML zaten network-first olduğu için çoğu güncelleme otomatik gelir.

## Teknik
| | |
|---|---|
| Framework | Vanilla JS, sıfır dependency |
| Veri | localStorage (cihazda kalır) |
| Font | Outfit + JetBrains Mono |
| Tema | Navy `#0A0E1A` + Amber `#D4A574` |

---
*Stash — köşede sakla, her zaman bil.*
