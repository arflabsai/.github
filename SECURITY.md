# Güvenlik Politikası (Security Policy)

**Arf AI / Arf Labs** güvenliği ciddiye alır. `arflabs.com.tr` veya `arflabsai` depolarında bir güvenlik açığı tespit ederseniz lütfen herkese açık issue açmak yerine doğrudan bizimle iletişime geçin.

## Bildirim Kanalları

- **E-posta:** [`support@arflabs.com.tr`](mailto:support@arflabs.com.tr) veya [`kvkk@arflabs.com.tr`](mailto:kvkk@arflabs.com.tr)
- **RFC 9116:** [`https://arflabs.com.tr/.well-known/security.txt`](https://arflabs.com.tr/.well-known/security.txt)

## Kapsam İçi Uygulanan Önlemler

- Cloudflare Turnstile & IP-bağlı HMAC oturum doğrulaması
- Origin / Referer kilidi ve dağıtık hız sınırlaması
- SSRF korumalı URL okuyucu (`::ffff:`, ondalık/hex IP engelleme, manuel redirect sınırı)
- İzole `sandbox="allow-scripts"` kod önizleme paneli
- Rota bazlı Content-Security-Policy & HSTS preload
- Prompt injection veri çerçevelemesi (`<veri_kaynagi>`)
