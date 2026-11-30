# Borang Soal Selidik Kesihatan (Template)

Borang bantuan untuk client isi soalan kesihatan, gaya hidup dan perlindungan sedia ada
sebelum consultant isi borang permohonan rasmi. Struktur: Life 1 (Anak), Life 2 (Ibu/Bapa),
Participant (Ibu/Bapa).

Tiada nama client dalam kod. Client taip nama sendiri, atau consultant isi awal melalui link.

## Link untuk client

```
https://izyan0102.github.io/MyForm/
```

Dengan nama terisi awal:

```
https://izyan0102.github.io/MyForm/?anak=NAMA+ANAK&bapa=NAMA+IBU+BAPA
```

| Parameter | Fungsi | Wajib? |
|---|---|---|
| `anak` | Nama penuh anak (Life 1) diisi awal | Tidak |
| `bapa` | Nama penuh ibu/bapa (Life 2 & Participant) diisi awal | Tidak |
| `wa` | Tukar nombor WhatsApp penerima (format 60xxxxxxxxx). Default: 60182264395 | Tidak |

Nota privasi: nama dalam link boleh dilihat oleh sesiapa yang dapat link tersebut. Hantar link
terus kepada client sahaja (WhatsApp peribadi), jangan kongsi di media sosial. Kalau nak lebih
selamat, hantar link tanpa `anak` dan `bapa` dan biar client taip sendiri.

## Data

Jawapan disimpan sementara dalam tab pelayar sahaja (sessionStorage): kekal jika page di-refresh, tetapi dipadam bila tab ditutup atau selepas ringkasan dijana. Tiada data dihantar ke server.
Client hantar ringkasan dan gambar bertandatangan sendiri melalui WhatsApp.
