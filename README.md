<p align="center">
  <img src="resources/icon.png" alt="WiramusFrame logosu" width="120">
</p>

<h1 align="center">WiramusFrame</h1>

<p align="center">
  <b>Warframe için açık kaynak, Overwolf'suz yardımcı:</b><br>
  Türkçe relic ödül overlay'i, envanter, ustalık planı ve market.
</p>

<p align="center">
  <a href="https://github.com/Wiramuss/wiramusframe/releases/latest"><img alt="Son sürüm" src="https://img.shields.io/github/v/release/Wiramuss/wiramusframe?label=s%C3%BCr%C3%BCm"></a>
  <a href="https://github.com/Wiramuss/wiramusframe/releases"><img alt="İndirme" src="https://img.shields.io/github/downloads/Wiramuss/wiramusframe/total?label=indirme"></a>
  <a href="LICENSE"><img alt="Lisans: GPL-3.0" src="https://img.shields.io/github/license/Wiramuss/wiramusframe?label=lisans"></a>
  <a href="https://github.com/Wiramuss/wiramusframe/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Wiramuss/wiramusframe/actions/workflows/ci.yml/badge.svg"></a>
  <a href="#güvenlik-ve-virüs-taraması"><img alt="VirusTotal taraması" src="https://img.shields.io/badge/VirusTotal-her%20s%C3%BCr%C3%BCm%20taran%C4%B1r-394EFF?logo=virustotal&logoColor=white"></a>
  <a href="https://github.com/sponsors/Wiramuss"><img alt="Destek ol" src="https://img.shields.io/badge/destek-GitHub%20Sponsors-ea4aaa"></a>
</p>

<p align="center"><a href="README.en.md">English</a> · <a href="https://github.com/Wiramuss/wiramusframe/releases/latest"><b>İndir</b></a> · <a href="CHANGELOG.md">Değişiklik günlüğü</a></p>

<p align="center"><img src="docs/screenshots/overlay-oyun-ici.png" alt="Relic ödül ekranında WiramusFrame kartları: platin, ducat, en iyi seçim ve set durumu" width="820"></p>
<p align="center"><em>Türkçe oyunda relic ödül ekranı: her parçanın üstünde platin, ducat, ★ en iyi seçim ve set durumu.</em></p>

Relic açtığında her ödülün **platin ve ducat değerini**, setinden **kaç parçan olduğunu** ve "alırsam ne olur"u
**oyunun üstünde** gösterir. Oyun **Türkçe olsa bile** çalışır. Windows için kendi başına çalışan bir uygulamadır; Overwolf gerekmez.

> Bağımsız bir hayran projesidir. Digital Extremes, Warframe veya warframe.market ile ilişkili değildir.
> Warframe ve ilgili adlar Digital Extremes Ltd.'nin markalarıdır. Uygulamayı kullanarak [Kullanım Şartları](TERMS.md)'nı kabul etmiş olursun.

## İçindekiler

[Özellikler](#özellikler) · [Kurulum](#kurulum) · [Nasıl çalışır?](#nasıl-çalışır) · [Güvenlik ve virüs taraması](#güvenlik-ve-virüs-taraması) · [Gizlilik](#gizlilik) · [SSS](#sss) · [Kaynaktan derleme](#kaynaktan-derleme) · [Katkı](#katkı-ve-destek) · [Lisans](#lisans)

## Özellikler

### Relic ödül overlay'i
Ödül ekranı açıldığında kartlar kendiliğinden çıkar: platin, ducat, ★ en iyi seçim, "SETİ TAMAMLAR / SETE LAZIM 2/4 / FAZLA" ve kasada (vaulted) bilgisi. Elle taramak için **Ctrl+Shift+R**.

<p align="center"><img src="docs/screenshots/tarama-gecmisi.png" alt="Overlay ve taramalar ekranı: son relic taramaları" width="760"></p>

### Genel bakış
Ustalık seviyesi, platin/ducat/kredi/endo ve satılabilir envanter değerin tek bakışta.

<p align="center"><img src="docs/screenshots/genel-bakis.png" alt="Genel bakış ekranı" width="760"></p>

### Envanter
Prime parçalar, setler, eksik parçalar, toplam değer ve "fazlaları" filtresi; tek tıkla warframe.market ilanı.

<p align="center"><img src="docs/screenshots/envanter.png" alt="Envanter ekranı" width="760"></p>

- **Ekrandan tarama:** oyunda Envanter/Dökümhane sayfası açıkken **Ctrl+Shift+I**: görünen eşyalar ve adetler okunur.
- **Ödül ekranı:** oyunun gösterdiği "N Mevcut" adetleri envantere yazılır.
- **EE.log:** açtığın relic envanterinden otomatik düşülür.

### Relic planlayıcı
Ortalama platin/ducat değerine göre hangi relicleri açmanın daha kârlı olduğunu sıralar.

<p align="center"><img src="docs/screenshots/relic-planlayici.png" alt="Relic planlayıcı" width="760"></p>

### Hızlı ustalık planı
Sonraki ustalık seviyesi (MR) için eşyaları görev görev gruplar: aynı görevde kuşan, 30. seviyeye çıkar.

<p align="center"><img src="docs/screenshots/ustalik.png" alt="Ustalık yardımcısı ve hızlı plan" width="760"></p>

### Setler, dökümhane, rivenler, market
Set ilerlemesi ve set/parça fiyat karşılaştırması, dökümhane takibi, rivenler ve warframe.market ilanları.

<p align="center"><img src="docs/screenshots/setler.png" alt="Set yöneticisi ekranı" width="760"></p>

## Kurulum

1. [Releases](https://github.com/Wiramuss/wiramusframe/releases/latest) sayfasından `WiramusFrame-Setup-x.y.z.exe` dosyasını indir.
2. İstersen [doğrula](#kurulum-dosyasını-doğrulama).
3. Çalıştır. Kurulum dosyası henüz **kod imzalı değil**, bu yüzden Windows SmartScreen "Bilinmeyen yayıncı" uyarısı verebilir:
   **Ek bilgi → Yine de çalıştır**.
4. İlk açılışta Kullanım Şartları'nı oku ve kabul et.
5. Warframe'i **Kenarlıksız tam ekran** veya pencere modunda çalıştır (overlay'in görünmesi için).
6. Relic açtığında kartlar kendiliğinden çıkar.

## Nasıl çalışır?

- Ödül ekranının **ekran görüntüsünü** alıp **OCR** (Tesseract) ile eşya adlarını okur ve oyun verisiyle eşleştirir.
- Relic'in ne zaman açıldığını oyunun kendi yazdığı **EE.log** dosyasından anlar.
- Fiyatlar warframe.market'ten, eşya verisi Digital Extremes'in herkese açık dışa aktarımlarından gelir.
- Oyuna kod enjekte etmez, oyun dosyalarını değiştirmez, oyunda otomatik işlem yapmaz.
- Arayüz: Electron + React + TypeScript. Kaynak: `src/core` (OCR, oyun verisi, envanter, EE.log), `src/main` (Electron, overlay), `src/renderer` (arayüz).

## Güvenlik ve virüs taraması

**Her sürümün kurulum dosyası GitHub Actions tarafından otomatik olarak [VirusTotal](https://www.virustotal.com/)'da taranır;
tarama bağlantısı sürüm notlarına eklenir.** Ayrıca `SHA256SUMS.txt` yayınlanır. Yalnızca bu deponun
[Releases](https://github.com/Wiramuss/wiramusframe/releases) sayfasından indirdiğin dosyalara güven. Sürümler, kaynak koddan
`.github/workflows/release.yml` ile derlenir; iş akışı herkese açıktır.

> Dürüst not: Tarama bağlantısı eklenmemiş eski bir sürüm (ör. yerelde derlenmiş v0.2.0) için VirusTotal'a dosyayı kendin de yükleyebilirsin.
> İmzasız yeni uygulamalarda tek tük antivirüs motorunun "yanlış pozitif" vermesi olasıdır; şüphede kaynak kodu inceleyip kendin derleyebilirsin.

### Kurulum dosyasını doğrulama

```powershell
Get-FileHash .\WiramusFrame-Setup-0.2.0.exe -Algorithm SHA256
```

Çıktı, sürümdeki `SHA256SUMS.txt` içindeki değerle aynı olmalıdır.

### İsteğe bağlı otomatik envanter (bellek okuma) hakkında şeffaflık

Varsayılan olarak **kapalıdır** ve ayarlardan açık onay gerektirir. Açılırsa uygulama, çalışan `Warframe.x64.exe` sürecinin belleğinden
**yalnızca senin kendi oturum bilgini** (`accountId` ve `nonce`) **salt-okunur** (`PROCESS_VM_READ`) okur ve bunu yalnızca
Digital Extremes'in envanter uç noktasına, kendi envanterini çekmek için gönderir. Yazma veya enjeksiyon yoktur (bkz. `src/core/memory.ts`).

- Bellek okuyan her araç gibi, bu özellik bazı antivirüslerde **sezgisel (heuristic) tespitleri** tetikleyebilir.
- Bu yöntem Warframe kullanım koşullarına **aykırı sayılabilir** ve hesabının askıya alınmasına yol açabilir. Sorumluluk kullanıcıya aittir ([TERMS.md](TERMS.md)).
- Riskten kaçınmak için kapalı bırak; envanterini **ekrandan tarayarak** (Ctrl+Shift+I) veya JSON içe aktararak doldurabilirsin.

Güvenlik açığı bildirimi için [SECURITY.md](SECURITY.md).

## Gizlilik

Reklam, analitik veya telemetri yoktur; geliştiricilere veri gönderilmez (koddaki ağ adresleri: warframe.market, Digital Extremes'in
herkese açık verileri/görselleri, warframestat.us fiyat verisi ve yalnızca isteğe bağlı otomatik envanter açıksa DE envanter uç noktası).
Ayarların, envanterin ve tarama geçmişin yalnızca `%APPDATA%\WiramusFrame` altında, bilgisayarında kalır. Ayrıntı: [PRIVACY.md](PRIVACY.md).

## SSS

**Ban olur muyum?** Varsayılan modda yalnızca ekran görüntüsü ve EE.log okunur; oyuna müdahale yoktur. Yine de Digital Extremes harici yazılımlarda riski
kullanıcıya bırakır ve hiçbir garanti verilemez. Bellek okumalı otomatik envanter daha risklidir ve varsayılan kapalıdır.

**Overlay görünmüyor.** Oyunu "Kenarlıksız tam ekran" veya pencere modunda çalıştır; Ctrl+Shift+R ile elle tara.

**Ödül yanlış okundu.** [OCR hata formu](https://github.com/Wiramuss/wiramusframe/issues/new?template=ocr-yanlis-odul.yml) ile ekran görüntüsünü gönder (başkalarının adlarını karart).

**Hangi diller?** Arayüz Türkçe/İngilizce; relic ödül okuma Türkçe ve İngilizce oyunda çalışır. Yeni dil katkıları çok değerlidir.

**macOS / Linux?** Şimdilik yalnızca Windows.

## Kaynaktan derleme

Gereksinimler: Windows, Node.js 22 (`.nvmrc`), Python 3 (`pip install pillow`).

```bash
npm ci
python scripts/gen_fixtures.py 60 99  # sentetik ödül ekranları (OCR testleri için)
npm run typecheck && npm test
npm start                             # derle + çalıştır
npm run dist                          # release/ içine kurulum dosyası
```

## Katkı ve destek

- Hata bildir / özellik iste: [Issues](https://github.com/Wiramuss/wiramusframe/issues/new/choose)
- Kod katkısı: [CONTRIBUTING.md](CONTRIBUTING.md). En çok istenen: yeni oyun dili, Linux desteği.
- Bağış: [GitHub Sponsors](https://github.com/sponsors/Wiramuss). Bağış ek özellik veya destek garantisi doğurmaz.

**Kod imzalama:** ücretsiz kod imzalama [SignPath.io](https://about.signpath.io/) tarafından, sertifika [SignPath Foundation](https://signpath.org/) tarafından sağlanması planlanmaktadır; henüz imzalı sürüm yoktur.

## Yol haritası

- [ ] Relic ödül okuma için daha fazla oyun dili
- [ ] Linux desteği (Proton/Wine EE.log yolu, AppImage)
- [ ] Uygulama içinden günlük oyun verisi güncellemesi
- [ ] İmzalı kurulum dosyası

## Lisans

[GPL-3.0](LICENSE). **Sorumluluk reddi:** WiramusFrame bağımsız bir hayran projesidir; Digital Extremes veya warframe.market ile ilişkili,
onlar tarafından onaylanmış ya da desteklenmiş değildir. Warframe, Digital Extremes Ltd.'nin ticari markasıdır. Yazılım "olduğu gibi" sunulur;
hesap askıya alınması dahil hiçbir sonuçtan geliştiriciler sorumlu değildir.
