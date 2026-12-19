# Analisis Gaya Pak Long (Selagi Ada Rindu)

Rakaman rujukan: fail audio Selagi Ada Rindu yang ustaz kongsi melalui Google Drive pada 19 Disember 2026. Fail itu dirakam dari video YouTube saluran "hiburan dulu dan kini". Fail audio tidak disimpan dalam repo.

Claude tak boleh mendengar audio, jadi rakaman dianalisis dengan librosa (Python). Tempo diambil dari autokorelasi onset, kunci dari profil chroma Krumhansl, kord dari padanan templat chroma setiap dua ketukan, dan kekuatan bunyi dikira setiap 10 saat. Semua angka ialah anggaran mesin dan perlu disemak dengan telinga.

## Dapatan

| Perkara | Hasil |
|---|---|
| Panjang | 4:24 |
| Tempo | 103 BPM. Autokorelasi juga ada puncak pada 69.8 dan 51.7 BPM. Kitaran terkuat 2.32 saat, sama dengan satu bar 4 ketukan pada 103 BPM |
| Meter | 4/4, nadi not lapan (sekitar 207 not lapan seminit) |
| Corak kick | Kick (40 hingga 120 Hz) berulang setiap 0.86 saat (3 not lapan) dan setiap bar, tapi lemah pada setengah bar. Ini padan dengan corak 3+3+2 |
| Kunci | B minor (relatif D major). Lagu bermula dan berakhir pada Bm |
| Kord paling kerap | A, Bm, D, Em, kemudian E, G, F#, Gm |
| Pusingan utama | D, A, Em, Bm (lebih kurang satu bar setiap kord), berulang sepanjang bait dan korus |
| Intro | Bm, A, G, A, Em, Bm |
| Hujung frasa | F# major ke Bm (sekitar 1:33 dan 3:02), E major sebagai kord pinjaman |
| Naik kunci | Tidak dikesan. Kord pada minit terakhir masih dalam B minor |
| Dinamik | RMS 0.16 hingga 0.22 sepanjang lagu (beza sekitar 3 dB). Bahagian paling kuat sekitar 2:50 hingga 3:10 |
| Spektrum | 20 hingga 60 Hz: 3.3%, 60 hingga 120 Hz: 6.3%, 120 hingga 250 Hz: 7.2%, 250 Hz hingga 2 kHz: 31.8%, 2 hingga 6 kHz: 34.3%, 6 hingga 11 kHz: 16.8% |
| Nisbah harmonik ke perkusif | 3.3 (alat bernada lebih menonjol daripada dram) |

## Konteks dari Sumber

- Pak Long (Shafie Ahmad) mula dikenali sebagai komposer pada era 90-an melalui Cinta Pantai Merdeka untuk Jinbara. Kopratasa pernah ajak beliau buat album bersama.
- Beliau mencipta Al-Jannah (Mawi, 2004), yang menang Lagu Nasyid Popular Anugerah Era 2008.
- Album Selagi Ada Rindu terbitan Kacip Emas (Kedah) dilancar di utara Semenanjung pada 2008. Selepas lagu tajuknya mencecah 1.3 juta tontonan di YouTube, FMC Music edar album ke seluruh negara.
- Lagu Selagi Ada Rindu juara carta berminggu-minggu di Mutiara FM, Kedah FM, Langkawi FM, Perlis FM, Perak FM, Sabah FM dan THR Gegar.
- Album tercalon Album Pop Etnik Terbaik AIM 16 (2009).
- Kulit album tunjuk beliau dengan gitar akustik-elektrik, berbaju Melayu.

## Perkara Belum Disahkan

- Alat etnik yang sebenar dalam rakaman (biola, akordion, gendang, rebana, seruling). Dimasukkan dalam prompt berdasarkan kategori Pop Etnik.
- Jenis suara Pak Long. Pengesan pic tak dapat asingkan vokal daripada muzik.
- Sama ada gitar elektrik herot ada pada korus.

## Sumber

- [Cakap Bual 2011: Pak Long, dari komposer menjadi penyanyi](https://cakapbual.blogspot.com/2011/08/pak-long-dari-komposer-menjadi-penyanyi.html)
- [Iluminasi 2020: Biodata Pak Long](https://iluminasi.com/bm/biodata-pak-long-penyanyi-selagi-ada-rindu-yang-meninggal-dunia.html)
- [Harakah Daily 2020](https://harakahdaily.net/2020/03/02/pak-long-shafie-ahmad-kembali-kerahmatullah/)
- [Berita Harian 2020](https://www.bharian.com.my/amp/hiburan/lain-lain/2020/02/653390/bhplus)
