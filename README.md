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
