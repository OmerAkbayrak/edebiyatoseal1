# Sözcük Avı — Edebiyat Oyunları

Hafıza, Tabu ve Casus oyunlarını içeren React + Vite uygulaması. Uygulama tarayıcıda çalışır; yayınlamak için ayrıca Node.js sunucusu, veritabanı veya API anahtarı gerekmez.

## Yerel çalıştırma

Gereksinim: Node.js 22.16.0 (`.node-version` dosyasında sabitlenmiştir).

```bash
npm install
npm run dev
```

Üretim derlemesini yerelde kontrol etmek için:

```bash
npm run build
npm run preview
```

Derleme çıktısı `dist/` klasörüne oluşturulur.

## Render ile yayınlama

Bu proje **Render Static Site** olarak yayınlanmalıdır; Web Service seçilmemelidir. `render.yaml` dosyası Blueprint üzerinden otomatik ayarları içerir.

### Blueprint ile (önerilen)

1. Projenin içindeki dosyaları bir GitHub deposunun kök dizinine yükleyin. Kök dizinde `package.json` ve `render.yaml` bulunmalıdır.
2. Render panelinde **New → Blueprint** seçeneğinden bu depoyu bağlayın.
3. Render, `render.yaml` dosyasını okuyarak derleme komutunu ve yayın klasörünü otomatik ayarlar.
4. Oluşturulan Static Site dağıtımı tamamlandığında size verilen `onrender.com` adresinden açılır.

### Panelden elle oluşturma

Blueprint kullanmadan Static Site oluşturacaksanız şu değerleri girin:

| Ayar | Değer |
| --- | --- |
| Service Type | Static Site |
| Build Command | `npm install && npm run build` |
| Publish Directory | `dist` |
| Node.js | `.node-version` dosyasından `22.16.0` |

Herhangi bir Environment Variable eklemeniz gerekmez. `GEMINI_API_KEY`, `APP_URL` veya sunucu portu kullanılmaz.

## Notlar

- Oyunların mevcut akışı, içerikleri ve görselleri korunmuştur.
- Görsellerin üretim derlemesinde de erişilebilir kalması için `vite.config.ts` içindeki `src/assets` kopyalama eklentisi korunmuştur.
- Uygulama istemci tarafında çalıştığı için ayrıca `npm start`, Express sunucusu veya `PORT` ayarı kullanılmaz.
