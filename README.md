# 📮 adres

**Türkçe adres ayrıştırıcı ve normalleştirici.** Kullanıcının serbestçe yazdığı adresi
mahalle, cadde, sokak, site, bina, blok, kapı no, kat, daire, posta kodu, ilçe ve il
alanlarına ayırır; standart biçimde yeniden yazar.

**[▶ Tarayıcıda dene](https://zeusgromx.github.io/turkish-address-parser/)** · Bağımlılık yok · TypeScript · ESM + CJS · MIT

[English](#english)

```ts
import { parse, normalize } from "turkish-address-parser";

parse("ATATÜRK MH. CUMHURIYET CD NO:5 D:3 34710 KADIKÖY/ISTANBUL");
// {
//   mahalle: "Atatürk Mahallesi",
//   cadde: "Cumhuriyet Caddesi",
//   kapiNo: "5",
//   daire: "3",
//   postaKodu: "34710",
//   ilce: "Kadıköy",
//   il: "İstanbul",
//   ilKodu: 34,
//   diger: [],
//   uyarilar: []
// }

normalize("alsancak mah 1453 sokak no 5 d 2 konak izmir");
// "Alsancak Mahallesi 1453 Sokak No: 5 Daire: 2 Konak/İzmir"
```

## Neden?

E-ticaret, kargo, CRM ya da fatura yazan herkes aynı sorunu yaşar: kullanıcılar adresi
tek bir kutuya, her biri farklı biçimde yazar.

- `Mah.`, `Mh`, `Mahallesi` · `Cad.`, `Cd`, `Caddesi` · `Sok.`, `Sk`, `Sokağı`
- `No:5/3`, `No 5 D 3`, `Dış Kapı No: 5 İç Kapı No: 3`, `Kat:2`, `2. Kat`, `Zemin Kat`
- `KADIKÖY/İSTANBUL`, `Kadıköy, İstanbul`, `kadikoy istanbul`
- Türkçe olmayan klavyeyle yazılmış `CUMHURIYET`, `ISTANBUL`

`adres` bunları tek tip alanlara çevirir. Kargo etiketi basmak, adresleri veritabanında
eşleştirmek, tekrar eden müşterileri bulmak ya da formu otomatik doldurmak kolaylaşır.

## Kurulum

```bash
npm install turkish-address-parser
```

> **Not:** Paket henüz npm'de yayınlanmadı ([#6](https://github.com/zeusgromx/turkish-address-parser/issues/6)). Yayınlanana kadar kaynaktan derleyip kullanabilirsin:
>
> ```bash
> git clone https://github.com/zeusgromx/turkish-address-parser.git
> cd turkish-address-parser
> npm install && npm run build
> npm link
> ```
>
> Sonra kendi projende `npm link turkish-address-parser` ile bağlayabilirsin.

Node 20+, Deno, Bun ve tarayıcılarda çalışır. Hiçbir bağımlılığı yoktur ve adres
hiçbir yere gönderilmez.

## Kullanım

### `parse(girdi): Adres`

| Alan | Örnek | Açıklama |
|---|---|---|
| `mahalle` | `"Atatürk Mahallesi"` | `Mah.`, `Mh`, `Mahalle` → `Mahallesi` |
| `koy` | `"Yeşilköy Köyü"` | |
| `cadde` | `"Bağdat Caddesi"` | |
| `bulvar` | `"Atatürk Bulvarı"` | |
| `sokak` | `"123. Sokak"`, `"Moda Sokağı"` | `Çıkmazı` da sokak sayılır |
| `meydan` | `"Taksim Meydanı"` | |
| `site` | `"Yıldız Sitesi"`, `"Mavi Evleri"` | |
| `bina` | `"Güneş Apartmanı"`, `"Kanyon Plaza"` | |
| `blok` | `"B"` | `B Blok`, `Blok: B`, `b blk` |
| `kapiNo` | `"5"`, `"12A"` | `No:5`, `No:5/3`, `Dış Kapı No: 5` |
| `kat` | `"2"`, `"Zemin"`, `"Bodrum"` | `Kat:2`, `K:2`, `2. Kat`, `Zemin Kat` |
| `daire` | `"3"` | `D:3`, `Daire 3`, `No:5/3`, `İç Kapı No: 3` |
| `postaKodu` | `"34710"` | İl öneki geçerli olan 5 haneli sayı |
| `ilce` | `"Kadıköy"` | İlden hemen önceki kelime |
| `il` | `"İstanbul"` | 81 il; `ISTANBUL`, `istanbul`, `Urfa`, `K.Maraş` da tanınır |
| `ilKodu` | `34` | Plaka kodu |
| `diger` | `["Migros Karşısı"]` | Bir alana yerleştirilemeyen parçalar (tarifler) |
| `uyarilar` | `["Posta kodu 06000 Ankara iline ait, ama adreste İstanbul yazıyor."]` | Eksikler ve tutarsızlıklar |

### `normalize(girdi, secenekler?)` ve `format(adres, secenekler?)`

Standart sıra: mahalle, cadde/sokak, site, bina, blok, no, kat, daire, posta kodu ilçe/il.

```ts
normalize("Yıldız Sitesi B Blok Kat 2 Daire 8 Bahçeşehir 2. Kısım Mah. 34488 Başakşehir İstanbul", {
  bicim: "cok-satir", // kargo etiketi
});
// Bahçeşehir 2. Kısım Mahallesi
// Yıldız Sitesi B Blok Kat: 2 Daire: 8
// 34488 Başakşehir/İstanbul
```

Seçenekler: `bicim: "tek-satir" | "cok-satir"`, `digerDahil: boolean` (varsayılan `true`).

### Yardımcılar

```ts
import { ILLER, ilBul, ilByKod, ilByPostaKodu, trUpper, trLower, trTitle } from "turkish-address-parser";

ilBul("igdir");            // { kod: 76, ad: "Iğdır", bolge: "Doğu Anadolu" }
ilByPostaKodu("06420");    // { kod: 6, ad: "Ankara", ... }
trUpper("istanbul");       // "İSTANBUL"
trTitle("İSTİKLAL CADDESİ"); // "İstiklal Caddesi"
```

## Nasıl çalışır, sınırları neler?

- Kural tabanlıdır: önce etiketli değerleri (no, kat, daire, blok, posta kodu) çıkarır,
  sonra sondan il ve ilçeyi bulur, kalan kelimeleri `Mah.`/`Cad.`/`Sok.` gibi anahtar
  kelimelere göre gruplar.
- **İlçe listesi yok (henüz).** İlçe, ilden hemen önceki kelime kabul edilir; il
  yazılmamışsa yalnızca posta kodundan il biliniyorsa ilçe aranır. Tam ilçe listesiyle
  doğrulama yol haritasında.
- Büyük `I` harfi Türkçede `ı`dır ama Türkçe olmayan klavyeyle yazanlar onu `i` için
  kullanır. Metinde hiç `İ` yoksa, sık geçen adres kelimeleri ve İstanbul, Ankara, İzmir
  ilçeleri sözlükten düzeltilir; diğer kelimeler ünlü uyumuyla tahmin edilir. Bu bir
  tahmindir: `uyarilar` ve `diger` alanlarını kontrol edin.
- Adresin gerçekten var olup olmadığını doğrulamaz. Bunun için UAVT/MAKS gibi resmi
  kaynaklar gerekir.

Yanlış ayrıştırılan bir adres bulursanız lütfen
[issue açın](https://github.com/zeusgromx/turkish-address-parser/issues/new) (kişisel bilgileri
değiştirerek). Her örnek bir test olur.

## Katkı

```bash
git clone https://github.com/zeusgromx/turkish-address-parser && cd adres
npm install
npm test        # vitest
npm run build   # dist/ + docs/adres.js
```

Yeni bir adres biçimi eklerken önce `test/parse.test.ts` dosyasına başarısız bir test yazın.

## Lisans

[MIT](LICENSE). İşinize yaradıysa bir ⭐ başkalarının da bulmasına yardım eder.

---

## English

**`adres` parses free-form Turkish postal addresses** into structured fields
(neighbourhood, street, building, block, door number, floor, flat, postal code, district,
province) and rewrites them in a standard format. Zero dependencies, TypeScript, ESM + CJS.

```ts
import { parse, normalize } from "turkish-address-parser";

parse("Atatürk Mah. Cumhuriyet Cad. No:5 D:3 34710 Kadıköy/İstanbul");
// { mahalle: "Atatürk Mahallesi", cadde: "Cumhuriyet Caddesi", kapiNo: "5", daire: "3",
//   postaKodu: "34710", ilce: "Kadıköy", il: "İstanbul", ilKodu: 34, diger: [], uyarilar: [] }
```

Field names are Turkish: `mahalle` (neighbourhood), `cadde` (avenue), `sokak` (street),
`bulvar` (boulevard), `site` (housing complex), `bina` (building), `blok` (block),
`kapiNo` (door number), `kat` (floor), `daire` (flat), `postaKodu` (postal code),
`ilce` (district), `il` (province), `ilKodu` (province/plate code), `diger` (unparsed
parts), `uyarilar` (warnings). It handles abbreviations, ALL CAPS, missing Turkish
characters and the dotless/dotted I problem.
[Try it in your browser](https://zeusgromx.github.io/turkish-address-parser/).
