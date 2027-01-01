# Petunjuk Kado Matcha

Website kado ulang tahun tema matcha: penerima main 3 mini-game dulu (kocok matcha, tangkap camilan, tiup lilin), menjawab pertanyaan rahasia, lihat foto, lalu membuka kado, membaca rencana hari itu, dan surat.

Semua ada di satu file: `index.html`. Tidak perlu internet, tidak ada data yang dikirim ke mana pun.

## Cara membuka

- **Di HP / laptop:** buka file `index.html` dengan browser (Chrome, Safari, Firefox).
- **Kirim ke dia:** unggah folder ini ke Cloudflare Pages (tarik-lepas folder di dashboard), lalu kirim tautannya. Bisa juga Netlify drop atau GitHub Pages.
- **Ganti nama lewat tautan (opsional):** tambahkan `#n=Nama&p=Pengirim` di akhir tautan, misalnya `index.html#n=Alya&p=Budi`. Ini hanya menimpa nama untuk pratinjau; yang tetap dipakai adalah isi `CONFIG`.

## Cara mengisi data kado

Buka `index.html` dengan editor teks (Notepad, VS Code). Cari tulisan `const CONFIG = {` di bagian atas skrip. Ganti isinya, lalu simpan.

```js
const CONFIG = {
  nama: "Nadia",                 // yang berulang tahun
  pengirim: "Raka",              // pemberi kado
  judul: "Selamat ulang tahun, {nama}!",
  sapaan: "Ada kado dari {pengirim}. Tapi bikin matchanya dulu, ya.",

  pertanyaan: "Kucing kita namanya siapa?",
  jawaban: ["mochi"],            // jawaban yang membuka kunci; boleh lebih dari satu, misal ["mochi", "moci"]
  petunjuk: [
    "Belum tepat. Petunjuk: makanan penutup Jepang yang lembut.",
    "Masih belum. Dia sedang menatapmu dari sofa, lho."
  ],

  foto: [
    { src: "", teks: "Matcha date pertama kita. Katanya rasanya kayak rumput." },
    { src: "", teks: "Seminggu kemudian, gelas kedelapan." },
    { src: "", teks: "Pulang malam pun tetap mampir buat satu gelas lagi." }
  ],

  kado: { judul: "Matcha sepuasnya seharian", catatan: "Tiga kafe, urutannya kamu yang tentukan" },
  rencana: [
    ["09.00", "Dijemput {pengirim}"],
    ["10.00", "Kafe pertama, sarapan dulu"],
    ["16.00", "Kafe ketiga, sambil nonton hujan"]
  ],

  surat: "Buat {nama},\n\nmakasih sudah ...",

  penutup: {
    judul: "Semoga tahun ini penuh hal baik, {nama}!",
    teks: "Kadonya sudah kamu buka sendiri tadi. Sampai jumpa di kafe pertama, ya."
  }
};
```

Catatan:

- `{nama}` dan `{pengirim}` otomatis diganti dengan isian di atas. Boleh dipakai di mana saja, termasuk di surat.
- **Pertanyaan rahasia:** jawaban tidak peka huruf besar/kecil. Beri pertanyaan yang cuma dia yang tahu jawabannya. Dua petunjuk muncul bergantian kalau jawabannya salah.
- **Foto:** untuk memakai foto asli, taruh file gambar (JPG/PNG) di folder yang sama dengan `index.html`, lalu isi `src` dengan nama file-nya, misal `src: "foto1.jpg"`. Rasio foto yang paling pas adalah 300:290 (hampir persegi); foto lain akan dipotong di tengah. Kalau `src` dikosongkan (`""`), yang tampil adalah ilustrasi contoh.
- **Surat:** `\n\n` berarti paragraf baru. Tanda pengirim di kanan bawah surat memakai `pengirim`.
- **Rencana:** setiap baris `[jam, kegiatan]`. Boleh ditambah atau dikurangi.

## Alur permainan

1. Sambutan: nama, pesan pembuka, tombol **Mulai** (musik mulai di sini).
2. **Kocok matcha**: ketuk mangkuk 14 kali sampai berbusa.
3. **Tangkap camilan**: geser keranjang, tangkap 6 camilan.
4. **Tiup lilin**: tahan tombol sampai tiga lilin padam.
5. **Pertanyaan rahasia**: kunci terbuka kalau jawabannya benar.
6. **Foto kalian**: ketuk foto untuk melihat berikutnya.
7. **Kado**: ketuk untuk membuka, lalu muncul voucher dan rencana hari itu.
8. **Surat** dan layar penutup.

Tombol **Lewati** ada di setiap permainan, jadi penerima bisa melompati permainan yang sulit. Tombol **×** di kiri atas mengulang dari awal (dengan konfirmasi). Tombol **suara** di kanan atas mematikan atau menyalakan musik dan efek suara.

## Catatan

- Musik dan efek suara dibuat langsung oleh browser (Web Audio), jadi tidak ada file audio.
- Huruf (Bagel Fat One dan Figtree, lisensi SIL Open Font License) sudah tertanam di dalam `index.html`.
- Tata letak sudah disesuaikan untuk HP portrait, HP landscape, dan layar laptop.
