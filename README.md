# 🎂 Template Birthday Surprise

Website hari jadi interaktif untuk orang tersayang: skrin pembuka, teks taip dengan bunyi keyboard, muzik latar, video kenangan, surat dalam sampul, kad peringatan, galeri gambar, kek dengan lilin (boleh tiup guna mic!) dan penutup dengan bunga api.

## Cara edit (5 minit)

1. Buka `index.html` dengan Notepad / VS Code.
2. Cari bahagian **`✏️ EDIT SINI`** (dalam `<script>` di bawah) dan tukar:
   - `name`: nama panggilan dia
   - `fullName`: nama penuh dia
   - `sender`: nama anda
   - `typingTitle` / `typingSubtitle`: ayat yang ditaip masa mula
   - `youtubeId`: ID lagu YouTube (contoh `https://youtube.com/watch?v=SRmSoTgOXiQ` → `SRmSoTgOXiQ`)
   - `WISHES`: 4 mesej kad peringatan
   - `PHOTOS`: senarai gambar galeri + caption (boleh tambah lebih)
3. **Surat**: cari `✏️ Tulis surat anda di sini` dalam `index.html` dan tukar perenggan `<p>...</p>`.
4. **Gambar**: letak gambar dalam folder `media/`.
   - Gambar latar utama (hero, skrin welcome, penutup) guna `media/photo-1.svg`. Untuk tukar, cari `photo-1.svg` dalam `index.html` dan ganti dengan nama fail gambar anda (contoh `media/kita.jpg`).
5. **Video**: letak video anda sebagai `media/video.mp4`.

## Cara share

Upload satu folder ni ke **Netlify Drop** (app.netlify.com/drop), **GitHub Pages** atau **Vercel**, kemudian hantar link kepada dia 💌

> Fungsi tiup lilin guna mic hanya berfungsi bila website dibuka melalui `https://`.
# template_birthday

## 🎁 9 template lain (keluarga, kawan & rakan sekerja)

Dalam folder [`templates/`](templates/). Buka **`templates/index.html`** untuk pratonton: ada butang di atas untuk tukar antara semua 10 template (termasuk template asal). Link terus ke satu template guna `#nama`, contoh `templates/index.html#bestie`.

| Folder | Untuk | Ciri utama |
|---|---|---|
| [`mak/`](templates/mak/) | Mak · Ibu · Mama | Kuntum bunga mekar jadi ucapan terima kasih, surat, album, doa |
| [`ayah/`](templates/ayah/) | Ayah · Abah · Papa | Muka depan surat khabar keluarga, pingat kehormatan, pesanan ayah |
| [`bestie/`](templates/bestie/) | Kawan baik | Group chat, kuiz "kenal aku tak?", dinding sebab, photo booth |
| [`adik-beradik/`](templates/adik-beradik/) | Adik · Abang · Kakak | Game arked LEVEL UP, stats, achievement, dialog RPG |
| [`budak/`](templates/budak/) | Kanak-kanak | Pecahkan belon untuk kejutan, lilin ikut umur |
| [`atuk-nenek/`](templates/atuk-nenek/) | Atuk · Nenek | Tulisan besar (A−/A+), ucapan cucu, album sepia, doa |
| [`rakan-sekerja/`](templates/rakan-sekerja/) | Bos · rakan pejabat | Kad terbuka, statistik kelakar, sticky-note dari pasukan |
| [`milestone/`](templates/milestone/) | 18/21/30/40/50/60 | Hitam & emas, kiraan umur, garis masa, "dulu vs kini" |
| [`sahabat-jauh/`](templates/sahabat-jauh/) | Kawan di luar negara | Airmail, kapal terbang, kiraan detik jumpa, poskad |

Cara edit sama: buka `index.html` dalam folder template, ubah bahagian **`✏️ EDIT SINI`**, dan letak gambar dalam `media/` (gambar contoh `.svg` boleh diganti dengan `.jpg`/`.png`).
