# Aralık Reels sprinti — Nuova Morio ve Palace

Hazırlandı: 29 Kasım 2026 (Pazar). Teslim: Pazartesi 30 Kasım 2026.
İstenen (sahibinin mesajı): Nuova Morio için en az 4 Reel, Palace için 4 Reel, her müşteri için 15 fotoğraf.

## Kart dağılımı (varsayım — değiştirilebilir)
Sahibi chat'leri "NM 12.1 … 12.9" diye adlandırdı; hangisinin hangi müşteriye ait olduğunu söylemedi. Şu dağılım varsayıldı:

| Chat | Müşteri | İş |
| --- | --- | --- |
| NM 12.1 – 12.4 | Nuova Morio | 4 Reel |
| NM 12.5 | Nuova Morio | 5. Reel (yedek, “4+”) |
| NM 12.6 – 12.9 | Palace | 4 Reel |
| FOTO-NM, FOTO-PAL | her biri | 15 fotoğraf |
| 00 envanter × 2, 99 teslim | ortak | envanter ve toplu export/QC |

## Neden böyle bölündü
Mevcut otomasyon her Reel'i baştan sona tek chat'te yürütüyor; footage her seferinde yeniden taranıyor ve export tek tek alınıyor. Hızlandıran üç değişiklik:

1. **Envanter bir kez.** Müşteri başına tek chat footage'ı tarar (proxy, zaman kodlu envanter, seçme havuzu). Dokuz Reel chat'i taramayı tekrar etmez.
2. **Düşünme paralel, Premiere sıralı.** Konu, kanca, vuruş planı ve seçmeler dokuz chat'te aynı anda ilerler. Premiere tek bir uygulama olduğu için aynı anda yalnızca bir chat ona yazar (`premiere-sirasi.md`). Bu bir varsayımdır: aynı anda iki chat'in Premiere'i sürmesi denenmedi.
3. **Bitirme toplu.** Look tarifi müşteri başına bir kez yazılır, export ve QC en sonda tek chat'te toplu yapılır.

Fotoğraflar Premiere'e bağlı değildir; baştan itibaren ayrı iki chat'te paralel yürür.

## Sıra
1. `00-envanter-nuova-morio.md` ve `00-envanter-palace.md` (art arda; ikisi de Premiere kullanır) · aynı anda `FOTO-NM.md`, `FOTO-PAL.md`
2. `NM-12.1.md` … `NM-12.9.md` — hepsini aç; konu ve kanca onaylarını ver; Premiere sırası kendiliğinden ilerler
3. `99-teslim.md`

## Senin onay vereceğin yerler
Her Reel'de: konu, kanca seçimi, ekrandaki metin. Müşteri başına: look tarifi. Sonda: export ayarları. Fotoğrafta: 15'lik seçki, logo ve adres.

## Bu sistemin yapmadığı
Kurguyu bulut oturumu yapamaz: footage ve Premiere iş istasyonundadır ve o klasör bulut oturumlarına açık değildir. Bu dosyalar iş istasyonundaki chat'lere yapıştırılacak başlangıç komutlarıdır. Süreler ölçülmedi; Pazartesi'ye yetişeceğine dair bir garanti yoktur.

## Kullanılan skill'ler
Hepsi sahibinin 17 Kasım taramasında kurulu görünen kendi skill'leri: `media-analysis`, `premiere-proxy-conform`, `premiere-auto-selects`, `adobe-premiere-pro`, `ok-film-editing-style`, `anthropic-skills:food-reel-menu-1`, `social-media-skills:hook-writer`, `premiere-social-reframe`, `premiere-captions`, `premiere-look-effects`, `premiere-batch-delivery`, `delivery-qc`, `codex:artifact-template-restaurants`, `codex:artifact-template-palace-restaurant-posts`. O taramadaki CA/PA 180+ repoların hiçbiri video kurgusu için değildi; dışarıdan yeni bir repo eklenmedi.
