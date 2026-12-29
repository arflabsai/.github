<div align="center">

<img src="https://raw.githubusercontent.com/arflabsai/.github/main/assets/banner.png" alt="Arf AI · Arf Labs" width="100%" />

# Arf AI Labs

**Türkiye odaklı, kaynak doğrulamalı ve çok formatlı yeni nesil yapay zekâ ekosistemi.**

*“Makine düşünebilir mi ve nasıl düşünebilir?” — Ord. Prof. Dr. Cahit Arf (Erzurum, 1959)*

<br />

[![Live Platform](https://img.shields.io/badge/Canl%C4%B1%20Platform-arflabs.com.tr-0284c7?style=for-the-badge&logo=cloudflare&logoColor=white)](https://arflabs.com.tr)
[![PageSpeed](https://img.shields.io/badge/PageSpeed-100%2F100-059669?style=for-the-badge&logo=lighthouse&logoColor=white)](https://arflabs.com.tr/teknoloji)
[![Benchmark R@1](https://img.shields.io/badge/Benchmark%20R%401-96.7%25-7c3aed?style=for-the-badge)](https://github.com/arflabsai/turkish-rag-benchmark)
[![Security](https://img.shields.io/badge/Security%20Audit-8%2F8%20Passed-0f172a?style=for-the-badge&logo=cloudflare&logoColor=38bdf8)](https://arflabs.com.tr/.well-known/security.txt)
[![YouTube](https://img.shields.io/badge/YouTube-%40arflabsai-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@arflabsai)
[![Instagram](https://img.shields.io/badge/Instagram-%40arflabsai-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/arflabsai/)

</div>

---

## Arf AI Nedir?

**Arf AI**, [Arf Labs](https://arflabs.com.tr) bünyesinde **Can Tezcan** ([cantezcan.com.tr](https://cantezcan.com.tr)) tarafından geliştirilen; Türkiye’nin diline, hukuk/eğitim/bilim ekosistemine ve gerçek zamanlı veri kaynaklarına odaklanan **kaynak doğrulamalı** yapay zekâ platformudur.

Sıfırdan yüksek maliyetli bir temel model eğitmek yerine mühendislik odağını **sistem mimarisine** taşır:

| Katman | Ne Sağlar? |
| :--- | :--- |
| **Hibrit Türkçe RAG** | Türkçe normalizasyon, eş anlamlı sorgu genişletme, `BM25 + 3-gram + RRF` sıralama ve satır içi `[1]` kaynak atfı. |
| **10+ Canlı Veri Aracı** | 81 il hava durumu & AQI, döviz, kripto, Kandilli son depremler, namaz vakitleri, resmî tatiller, TDK sözlük, OpenAlex, GitHub ve makro istatistikler. |
| **Çok Formatlı Üretim Stüdyosu** | Tek sohbetten temalı **PDF**, **Word (.docx)**, **PowerPoint (.pptx — 8 tema, 10 düzen)**, **Excel (.xlsx)**, **2× SVG→PNG** ve filigransız **AI görsel**. |
| **Vision & Tarayıcı İçi Python** | Fotoğraftan adım adım **KaTeX** matematik çözümü ve sunucusuz **Pyodide WASM** ile canlı Python + `matplotlib` grafikleri. |
| **Üretim Güvenliği & KVKK** | Cloudflare Turnstile + IP-bağlı HMAC oturum çerezi, Origin kilidi, SSRF IP filtresi, izole sandbox önizleme ve 6698 KVKK uyumlu şeffaf hafıza. |

---

## Ölçülebilir Başarı Metrikleri

<table>
  <tr>
    <td align="center" width="25%"><h3>%96.7</h3><sub>Recall@1 (60q Eval)</sub></td>
    <td align="center" width="25%"><h3>%100</h3><sub>Recall@5 (Hiç Kaçırmadı)</sub></td>
    <td align="center" width="25%"><h3>100 / 100</h3><sub>PageSpeed (Mobil & Masaüstü)</sub></td>
    <td align="center" width="25%"><h3>8 / 8</h3><sub>Canlı Güvenlik Testi</sub></td>
  </tr>
</table>

### 60 Soruluk Türkçe Bilgi Erişim Kıyaslaması

| Motor | Recall@1 | Recall@3 | Recall@5 | MRR | Ort. Gecikme |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Plain Keyword Baseline | %91.7 | %95.0 | %95.0 | 0.931 | 1.51 ms |
| **Arf AI Hybrid RAG** | **%96.7** (`+5.0`) | **%100.0** (`+5.0`) | **%100.0** (`+5.0`) | **0.983** (`+0.052`) | **1.98 ms** |

> Ham veri seti ve detaylı kategori raporları için → **[`arflabsai/turkish-rag-benchmark`](https://github.com/arflabsai/turkish-rag-benchmark)**

---

## Açık Depolarımız

- **[`turkish-rag-benchmark`](https://github.com/arflabsai/turkish-rag-benchmark)** — 60 soruluk tekrar üretilebilir Türkçe bilgi erişimi değerlendirme seti (`MIT License`).
- **[`brand-kit`](https://github.com/arflabsai/brand-kit)** — Resmî **Arf AI** logoları, renk paleti ve sosyal medya banner seti.
- **[`.github`](https://github.com/arflabsai/.github)** — Organizasyon profili, güvenlik politikası (`SECURITY.md`) ve topluluk kuralları.

---

## İletişim & Bağlantılar

| Kanal | Adres |
| :--- | :--- |
| **Canlı Platform** | [arflabs.com.tr](https://arflabs.com.tr) |
| **Kurucu & Geliştirici** | Can Tezcan · [`founder@arflabs.com.tr`](mailto:founder@arflabs.com.tr) · [cantezcan.com.tr](https://cantezcan.com.tr) |
| **Eğitim & Okullar** | [`edu@arflabs.com.tr`](mailto:edu@arflabs.com.tr) |
| **Sponsorluk & İş Birliği** | [`sponsor@arflabs.com.tr`](mailto:sponsor@arflabs.com.tr) · [`partnership@arflabs.com.tr`](mailto:partnership@arflabs.com.tr) |
| **Basın & KVKK** | [`press@arflabs.com.tr`](mailto:press@arflabs.com.tr) · [`kvkk@arflabs.com.tr`](mailto:kvkk@arflabs.com.tr) |
| **Sosyal Medya** | [YouTube @arflabsai](https://www.youtube.com/@arflabsai) · [Instagram @arflabsai](https://www.instagram.com/arflabsai/) |

<div align="center">
  <sub>© 2026 <strong>Arf Labs</strong> · Hazırlayan: <a href="https://cantezcan.com.tr">Can Tezcan</a> · <a href="https://arflabs.com.tr/gizlilik">Gizlilik & KVKK</a> · <a href="https://arflabs.com.tr/kosullar">Kullanım Koşulları</a></sub>
</div>
