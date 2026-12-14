# Güvenlik politikası / Security policy

## Desteklenen sürümler / Supported versions

Yalnızca [en son sürüm](https://github.com/Wiramuss/wiramusframe/releases/latest) güvenlik düzeltmesi alır.
Only the latest release receives security fixes.

## Açık bildirme / Reporting a vulnerability

Lütfen herkese açık issue **açma**. GitHub'ın özel bildirimini kullan:
**Security → [Report a vulnerability](https://github.com/Wiramuss/wiramusframe/security/advisories/new)**.
Please do **not** open a public issue; use GitHub's private vulnerability reporting.

Elimden geldiğince birkaç gün içinde yanıt vermeye çalışırım; bu gönüllü bir projedir ve süre garantisi yoktur.

## Sürüm bütünlüğü / Release integrity

- Her sürümün kurulum dosyası GitHub Actions ile taranır ([VirusTotal](https://www.virustotal.com/); bağlantı sürüm notundadır) ve `SHA256SUMS.txt` ile yayınlanır.
- Yalnızca bu deponun **Releases** sayfasından indirilen dosyalara güven. Doğrulama:
  `Get-FileHash .\WiramusFrame-Setup-x.y.z.exe -Algorithm SHA256`
- Kurulum dosyası henüz kod imzalı değildir (bkz. README).

## Kapsam / Scope

Kapsam: uygulama kodu, derleme/sürüm iş akışları, güncelleme/ağ davranışı. Oyunun (Warframe) kendi güvenlik sorunları kapsam dışıdır.
