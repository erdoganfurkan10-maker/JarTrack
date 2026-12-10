# JarTrack®
> Ne biriktirdiğini sen seç: her kayıt kavanoza düşen bir taş, dolan kavanoz rafa kalkar.

Erdo ekosisteminin **Track serisinden** üçüncü uygulama ([SportTrack®](https://github.com/erdoganfurkan10-maker/SportTrack), [FoodTrack®](https://github.com/erdoganfurkan10-maker/FoodTrack)). [Erdo UI](https://github.com/erdoganfurkan10-maker/erdo-ui) kitiyle yapılan ilk uygulama.
iPhone'da Safari → Paylaş → **Ana Ekrana Ekle** ile kurulur.

<p><img src="docs/sabirli-birikim.png" width="480" alt="Sabırlı birikim posteri"></p>

<p>
<img src="docs/kavanozlar.png" width="240" alt="Kavanozlar">
<img src="docs/kavanoz.png" width="240" alt="Kavanoz">
<img src="docs/raf.png" width="240" alt="Raf">
</p>

## Problem
Sayaç uygulamaları ya kuru bir sayı gösterir ya da seriler ve bildirimlerle insanı sıkıştırır. İyilik, koşu, okunan bölüm gibi küçük şeyleri saymak için sakin, kullanımı kendine ait bir araç istedim: amacını kullanıcının verdiği, açınca rahatlatan bir sayaç.

## Yaklaşım
Sayı yerine **kavanoz**. Her kayıt kavanoza düşen gerçek bir taş; taşlar fizikle yığılır, telefon eğilince kayar, cama çarpınca cam sesi çıkar.

- **Kavanozlar**: uygulama açılınca kavanozların kartlarıyla başlar; dokun, kavanoza gir.
- **Kavanoz**: dokun = taş at, basılı tut = notlu taş (ortasında kapak renginde nokta). Sağa kaydır = geri dön, taşlar savrulur.
- **Kapanış**: her kavanozun kuralı var: belirli taş sayısında, belirli sürede (hafta, ay, N gün) ya da kısıtsız (dolunca). Kapanınca kapak oturur, sağ alta tarihli etiket yapışır, kavanoz titreyip küçülür ve rafa gider.
- **Raf**: biten kavanozlar her sayacın kendi rafında, eskiden yeniye dizilir. Kavanoza dokununca önce özet, yukarı kaydırınca ayrıntılar.
- **Taş boyu sınıra göre**: 20 taşlık kavanozda taşlar iri, 150 taşlıkta küçük; sınıra ulaşınca kavanoz tepeye biraz kala dolar. Boy, açılışta kısa bir fizik denemesiyle kavanoz başına hesaplanır.
- **İki kavanoz tipi**: Normal (düz silindir, 60 taşa kadar) ve Büyük (omuzlu, 150 taşa kadar). Taş ve kapak rengi seçilir.

Tasarım dili Erdo UI'dan: Helvetica, buzlu üst başlık, yüzen hap menü, kayan kapsül seçici, alttan açılan paneller. Kişiliği **Taş ve kum**: sıcak taş grisi zemin, koyu kontur, düz renkli illüstrasyon kavanozlar.

## AI ile nasıl çalıştım
Fikir ve kararlar benim: kavanoz ve raf metaforu, kapanma kuralları, iki kavanoz tipi, kavanozun çizim dili (kalın kontur, düz renk), etiketin sağ altta kavanozla kesilmesi, cam kenarının koyulaşması, taş boyunun sınıra göre ayarlanması, açılışın kavanoz seçimiyle başlaması, renk paleti. Claude her adımda seçenek çizdi (kavanoz stilleri, raf ve menü taslakları, renk paletleri), ben seçtim; ardından prototipi yazdı, telefon boyutunda ekran görüntüleriyle test etti ve bu repoya taşıdı. Beğenmediğim denemeler (gerçekçi cam, gradyanlı taşlar, hilal gölgeli taşlar) geri alındı.

## Tasarım
- Erdo UI 0.3 detay kuralları: OKLCH palet, yarı saydam ayırıcılar, yazı kalınlığına eşit ikon çizgisi, bulanıklaşarak değişen ikon, başlık üstü etiket, `100lvh` uygulama kabuğu.
- Tema: [Taş ve kum](docs/tas-ve-kum-tema.md). Poster: [Sabırlı birikim](docs/sabirli-birikim.md).

## Teknolojiler
Tek dosya HTML, CSS ve JavaScript. Kütüphane yok, derleme adımı yok.
- Taş fiziği: Verlet entegrasyonu, daire-daire ve daire-duvar çarpışması (canvas)
- Sesler: Web Audio API ile üretilen cam tınısı ve kapanış sesi, ses dosyası yok
- Eğim: `DeviceOrientationEvent` (iPhone'da ilk dokunuşta izin ister)
- PWA: manifest + service worker, internetsiz açılır
- Veri: sadece cihazda (`localStorage`)

## Öğrendiklerim
- Bir tasarımı kelimeyle tarif etmek yerine seçenekleri yan yana görmek kararı çok hızlandırıyor.
- "Gerçekçi" her zaman daha iyi değil: düz renk ve kalın kontur, uygulamanın karakterini gradyandan daha iyi taşıdı.
- Taş boyunu formülle değil, küçük bir simülasyonla ayarlamak daha tutarlı sonuç verdi.

## Yeni sürüm yayınlarken
`sw.js` içindeki `CACHE` adını artır (`jartrack-v1` → `jartrack-v2`); telefon açılışta yeni sürümü kendiliğinden yükler.

## Sonraki adımlar
- Ana ekran widget'ı (uygulamayı açmadan taş atmak) için native iOS sürümü
- Yedekleme: verileri dışa / içe aktarma
- Kavanozları kendi çizimimle değiştirmek (arka cam katmanı + ön kontur katmanı)
