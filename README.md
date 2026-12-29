<p align="center">
  <img src="./assets/header-spider.svg" alt="Comic README Kit" width="100%" />
</p>

Koleksi aset **SVG polos bergaya komik noir** yang langsung jalan di GitHub README—tanpa server eksternal, tanpa JavaScript, tinggal ganti teks & warna langsung di file `.svg`.

---

## 1. Template Asset Komik (Polos & Siap Edit)

> Semua aset di bawah sengaja dibuat **polos** tanpa maskot supaya bebas kamu modifikasi sesuai identitas repo atau profilmu.

| Preview | File | Kegunaan | Snippet |
| :---: | :--- | :--- | :--- |
| <img src="./assets/cover-banner.svg" alt="cover-banner.svg" height="52" /> | `cover-banner.svg` | Banner judul komik + issue box + speedlines | `<img src="./assets/cover-banner.svg" />` |
| <img src="./assets/sfx-burst.svg" alt="sfx-burst.svg" height="52" /> | `sfx-burst.svg` | Stempel SFX starburst bergerigi | `<img src="./assets/sfx-burst.svg" />` |
| <img src="./assets/speech-bubble.svg" alt="speech-bubble.svg" height="52" /> | `speech-bubble.svg` | Balon bicara komik + halftone shadow | `<img src="./assets/speech-bubble.svg" />` |
| <img src="./assets/shout-bubble.svg" alt="shout-bubble.svg" height="52" /> | `shout-bubble.svg` | Balon teriak tajam untuk highlight | `<img src="./assets/shout-bubble.svg" />` |
| <img src="./assets/thought-cloud.svg" alt="thought-cloud.svg" height="52" /> | `thought-cloud.svg` | Awan pikiran + gelembung kecil | `<img src="./assets/thought-cloud.svg" />` |
| <img src="./assets/caption-box.svg" alt="caption-box.svg" height="52" /> | `caption-box.svg` | Kotak narator kuning + arsiran tinta | `<img src="./assets/caption-box.svg" />` |
| <img src="./assets/panel-strip.svg" alt="panel-strip.svg" height="52" /> | `panel-strip.svg` | Strip 3 panel miring untuk stats | `<img src="./assets/panel-strip.svg" />` |
| <img src="./assets/power-meter.svg" alt="power-meter.svg" height="52" /> | `power-meter.svg` | Bar skill / power level miring | `<img src="./assets/power-meter.svg" />` |
| <img src="./assets/action-divider.svg" alt="action-divider.svg" height="52" /> | `action-divider.svg` | Pembatas section petir + speedlines | `<img src="./assets/action-divider.svg" />` |
| <img src="./assets/comic-cta.svg" alt="comic-cta.svg" height="52" /> | `comic-cta.svg` | Tombol CTA miring + garis gerak | `<img src="./assets/comic-cta.svg" />` |
| <img src="./assets/comic-barcode.svg" alt="comic-barcode.svg" height="52" /> | `comic-barcode.svg` | Kotak barcode edisi komik open source | `<img src="./assets/comic-barcode.svg" />` |
| <img src="./assets/status-stamp.svg" alt="status-stamp.svg" height="52" /> | `status-stamp.svg` | Pita status live + spark komik | `<img src="./assets/status-stamp.svg" />` |
| <img src="./assets/episode-card.svg" alt="episode-card.svg" height="52" /> | `episode-card.svg` | Kartu project bergaya episode komik | `<img src="./assets/episode-card.svg" />` |
| <img src="./assets/social-strip.svg" alt="social-strip.svg" height="52" /> | `social-strip.svg` | Deretan tombol kontak miring | `<img src="./assets/social-strip.svg" />` |
| <img src="./assets/roadmap-arc.svg" alt="roadmap-arc.svg" height="52" /> | `roadmap-arc.svg` | Timeline / story arc roadmap | `<img src="./assets/roadmap-arc.svg" />` |
| <img src="./assets/stack-badges.svg" alt="stack-badges.svg" height="52" /> | `stack-badges.svg` | Cluster badge tech stack komik | `<img src="./assets/stack-badges.svg" />` |
| <img src="./assets/noir-quote.svg" alt="noir-quote.svg" height="52" /> | `noir-quote.svg` | Kotak kutipan / motto noir | `<img src="./assets/noir-quote.svg" />` |
| <img src="./assets/to-be-continued.svg" alt="to-be-continued.svg" height="52" /> | `to-be-continued.svg` | Footer klasik panah To Be Continued | `<img src="./assets/to-be-continued.svg" />` |
| <img src="./assets/comic-terminal.svg" alt="comic-terminal.svg" height="52" /> | `comic-terminal.svg` | Terminal shell komik + efek ketik | `<img src="./assets/comic-terminal.svg" />` |

## 2. Jenis Font Rekomendasi

| Gaya | Font | CSS `font-family` |
| :--- | :--- | :--- |
| Comic SFX / Judul | **Oswald Italic** | `font-family: 'Oswald', sans-serif; font-style: italic;` |
| Display Bold | **Bricolage Grotesque** | `font-family: 'Bricolage Grotesque', sans-serif;` |
| Editorial / Quote | **Fraunces** | `font-family: 'Fraunces', serif;` |
| Balon Teks | **Space Grotesk** | `font-family: 'Space Grotesk', sans-serif;` |
| Issue / Terminal | **JetBrains Mono** | `font-family: 'JetBrains Mono', monospace;` |

## 3. Preset Animasi CSS (GitHub-Safe)

Semua animasi memakai pure CSS `@keyframes` di dalam tag `<style>` SVG sehingga otomatis jalan di GitHub:

| Preset | Efek | Durasi |
| :--- | :--- | :--- |
| `stepped-tilt` | Miring patah-patah ala stop-motion komik | `1.8s steps(4) infinite` |
| `stepped-bounce` | Memantul pendek untuk balon alert | `1.4s steps(3) infinite` |
| `pendulum-swing` | Ayunan halus dari atas untuk caption box | `2.2s steps(4) infinite` |
| `typewriter` | Efek ketik + kursor berkedip untuk terminal | `4.2s steps(18) infinite` |
| `pulse-spark` | Denyut indikator live status | `1.3s steps(3) infinite` |

## Cara Pakai Cepat

1. Salin file `.svg` yang kamu mau dari folder `assets/` ke repo GitHub kamu.
2. Buka file `.svg` di editor teks, lalu ubah teks placeholder atau kode warna (`#E63946`, `#F4B942`, `#0E0E14`).
3. Tempel di `README.md` pakai tag `<img src="./assets/nama-file.svg" alt="Comic Asset" />`.

> **Live Gallery:** Aktifkan **GitHub Pages** pada branch utama untuk membuka katalog interaktif (`index.html`) lengkap dengan tombol Copy & Mode Gelap/Terang.

---

<p align="center">
  Dibuat dengan tinta hitam &amp; jaring laba-laba oleh <a href="https://github.com/krbara">@krbara</a> • Lisensi <a href="./LICENSE">MIT</a>
</p>
