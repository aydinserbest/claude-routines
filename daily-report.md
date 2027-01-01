# Günlük Playwright Test Raporu
**Tarih:** 2027-01-01 09:31 UTC

## Özet
- Toplam test: 9 (3 test x chromium, firefox, webkit)
- Geçen: 0
- Başarısız: 9

## Sonuç
Tüm testler başarısız oldu, ancak sebep testlerin kendisi veya example.com değil.

**Hata (sade özet):** Her üç tarayıcıda da `browserType.launch: Executable doesn't exist` hatası alındı. GitHub Actions ortamında Playwright tarayıcıları (chromium, firefox, webkit) kurulu değil, bu yüzden tarayıcı hiç açılamadı. Testler sayfaya ulaşmadan düştü.

**Olası sebep:** Workflow'da `npx playwright install --with-deps` adımı eksik, ya da Playwright sürümü güncellendi ve tarayıcı önbelleği (~/.cache/ms-playwright) eski kaldı. Selector değişikliği veya site kesintisi değil.

**Öneri:** Workflow dosyasına `npx playwright install --with-deps` adımını testlerden önce ekleyin.

Başarısız testler: should load successfully, should have a heading, should have a login button (her tarayıcıda).
