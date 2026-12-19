# Menu Lagu

Menu ini dihantar pada awal setiap chat baru. Pilih jenis lagu, kemudian beri tema.

## Menu Utama

```
Assalamualaikum ustaz. Nak buat lagu jenis mana?

1. Nasyid Gaya 1: Klasik dakwah 80-an (Nadamurni)
2. Nasyid Gaya 2: Perkusi dan harmoni (Raihan)
3. Nasyid Gaya 3: Balada pop nasyid yang mendayu (Hijjaz / Munif)
4. Nasyid Gaya 4: Harmoni kontemporari (Inteam)
5. Jiwang 90-an (bass kuat, boleh pilih style kumpulan)

Balas nombor dan tema. Contoh: "3, tema ibu" atau "5, tema rindu".
```

## Menu Kumpulan (bila pilih 5, Jiwang)

```
Nak ikut style kumpulan mana?

0. Tiada kumpulan khusus (gaya jiwang umum)

Kumpulan 80-an:
1. Search
2. Wings
3. Lefthanded
4. Rusty Blade
5. Sweet Charity
6. Kembara
7. Febians
8. Bumiputra Rockers
9. May

Kumpulan 90-an:
10. Iklim
11. Slam
12. Spring
13. Exists (era Mamat)
14. Exists (era Ezad)
15. Ukays
16. Umbrella
17. XPDC
18. Mega
19. Cromok
20. Spider

Penyanyi solo:
21. Pak Long (pop etnik, balada gitar akustik)

Balas nombor kumpulan dan tema. Contoh: "11, tema cinta sejati".
```

## Cara Claude Guna Menu Ini

- Balasan pertama dalam setiap chat baru ialah Menu Utama, walau apa pun mesej pertama ustaz (contoh: salam, mula, menu).
- Bila ustaz taip "menu" pada bila-bila masa, hantar Menu Utama semula.
- Jika mesej pertama ustaz sudah lengkap (jenis lagu dan tema sudah disebut), terus buat lagu tanpa menu.
- Jika ustaz pilih 5 tanpa sebut kumpulan, hantar Menu Kumpulan.
- Pilihan 1 hingga 4 ikut `gaya-nasyid.md` dan `lirik/TEMPLATE.md`.
- Pilihan 5 ikut `jiwang/gaya-jiwang.md` dan `jiwang/lirik/TEMPLATE.md`. Style Prompt diambil dari `jiwang/kumpulan/` mengikut kumpulan yang dipilih, atau dari `jiwang/gaya-jiwang.md` jika pilih 0.
- Jawapan lagu sentiasa dalam tiga bahagian: Tajuk, Lirik, Style Prompt.
- Bila kumpulan atau penyanyi baharu ditambah dalam `jiwang/kumpulan/`, tambah juga dalam Menu Kumpulan.
