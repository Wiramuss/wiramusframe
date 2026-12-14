# Katkı rehberi / Contributing

Katkıların için teşekkürler! Türkçe veya İngilizce yazabilirsin. / Turkish or English are both fine.

## Başlarken

Gereksinimler: Windows, Node.js 22 (`.nvmrc`), Python 3 + `pip install pillow` (test ekranları ve oyun verisi için).

```bash
npm ci
python scripts/build_data.py          # resources/gamedata.json (isteğe bağlı, hazır dosya depoda)
python scripts/gen_fixtures.py 60 99  # OCR test ekranları (tests/fixtures/generated, depoya girmez)
npm run typecheck && npm test
npm start                             # derle + çalıştır (npm run dev: geliştirme modu)
```

## Akış

1. Fork'la, `main`'den bir dal aç (`fix/...`, `feat/...`).
2. Küçük, odaklı değişiklikler yap; mümkünse test ekle.
3. `npm run typecheck` ve `npm test` geçmeli (CI aynısını çalıştırır).
4. `CHANGELOG.md` içindeki "Yayınlanmamış" bölümüne bir satır ekle.
5. Şablona uyarak PR aç.

## Kurallar

- **Oyuna dokunma:** oyuna kod enjekte eden, oyun dosyalarını değiştiren, oyun içinde otomatik işlem yapan
  (makro, bot) veya ağ trafiğini taklit eden katkılar kabul edilmez.
- **Gizlilik:** telemetri, analitik veya reklam eklenmez. Kullanıcı verisi bilgisayarından çıkmaz.
- **Görseller:** Digital Extremes'in logo veya sanat eserlerini depoya ekleme; eşya görselleri çalışma anında herkese açık kaynaklardan yüklenir.
- **Test ekranları:** gerçek oyun ekran görüntüsü eklerken başka oyuncuların adlarını karart; kişisel yol/ad/e-posta bulunmasın.
- Arayüz metinleri `src/renderer/i18n.ts` içinde hem TR hem EN olmalı.

## En çok istenen katkılar

1. **Yeni oyun dili** (relic ödül okuma): ilgili `tessdata` dil paketi + DE'nin `index_xx` eşya adları + test ekranları.
2. **Linux desteği:** Proton/Wine altında EE.log yolu, ekran yakalama, AppImage.
3. Hata bildirimleri: çözünürlük, oyun dili ve `%APPDATA%\WiramusFrame\scan-debug.log` ile birlikte.

Katkıların GPL-3.0 lisansıyla yayınlanır.
