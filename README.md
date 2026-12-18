# Portofolio Kolektif Siswa

Situs portofolio statis dengan arsip berisi konsep halaman alternatif.

## Menjalankan secara lokal

Buka `index.html` di peramban, atau sajikan folder ini dengan server web statis. Contoh jika Python tersedia:

```sh
python3 -m http.server 8000
```

Lalu buka <http://localhost:8000>. Halaman utama memakai CSS tertanam tanpa CDN Tailwind, sehingga tetap tampil rapi secara lokal. Fon menggunakan Google Fonts dan logo proyek KOMPAN masih dimuat dari situsnya, jadi koneksi internet diperlukan untuk fon dan logo tersebut.

## Struktur

- `index.html` — portofolio utama yang responsif.
- `prototypes/index.html` — arsip dan pintu masuk konsep desain alternatif.
- `prototypes/` — konsep halaman mandiri.
- `assets/previews/` — gambar pratinjau arsip.
- `docs/design-system.md` — catatan sistem desain yang digunakan konsep.
# boundless
