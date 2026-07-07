# Sistem Semakan Penghantaran Tugasan Murid

Aplikasi web ringkas untuk guru merekod penghantaran buku kerja atau tugasan murid, mengira mata terkumpul, dan memaparkan dashboard rekod untuk analisis serta cetakan.

## Fungsi Utama

- Dropdown kelas dan nama murid diambil daripada Google Sheet.
- Dropdown subjek diambil daripada Google Sheet.
- Rekod penghantaran murid:
  - Hantar + Lengkap: 3 mata
  - Hantar + Tidak Lengkap: 1 mata
  - Tidak Hantar + Tidak Hadir: 0 mata
  - Tidak Hantar + Tiada Sebab: -2 mata
- Dashboard rekod dengan tapisan kelas, subjek, julat tarikh dan nama tugasan.
- Kolum tarikh dinamik berdasarkan rekod.
- Warna status penghantaran:
  - Hijau: Lengkap
  - Kuning: Tidak Lengkap
  - Kelabu: Tidak Hadir
  - Merah: Tiada Sebab
- Fungsi cetak laporan dashboard.
- Simpan dan baca semula rekod melalui Google Apps Script.

## Struktur Fail

```text
.
├── index.html
├── README.md
└── apps-script
    └── Code.gs
```

## Cara Publish Di GitHub Pages

1. Buat repository baharu di GitHub.
2. Upload fail `index.html`, `README.md`, dan folder `apps-script`.
3. Pergi ke `Settings > Pages`.
4. Pada bahagian `Build and deployment`, pilih:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. Klik `Save`.
6. GitHub akan beri URL laman web selepas beberapa minit.

## Cara Setup Google Apps Script

1. Buka Google Sheet utama.
2. Pergi ke `Extensions > Apps Script`.
3. Padam kod sedia ada dan tampal kandungan daripada `apps-script/Code.gs`.
4. Klik `Save`.
5. Pergi ke `Deploy > Manage deployments`.
6. Klik `Edit`, pilih `New version`, kemudian `Deploy`.
7. Tetapan Web App:
   - Execute as: `Me`
   - Who has access: `Anyone`
8. Salin URL Web App yang berakhir dengan `/exec`.
9. Dalam `index.html`, cari:

```js
const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbzOQ80BJ6Go3peiM8MnJ4jOT6iX6L0k9T6Yyx-4c4BKPyUM8TfzMyZK-xTmO8Re1KTG/exec";
```

10. Pastikan URL tersebut ialah URL Web App Apps Script yang betul.

## Google Sheet Sumber Dropdown

Data kelas dan nama murid:

```text
KELAS, NAMA MURID
```

Data subjek:

```text
BIL, SUBJEK
```

Pautan CSV Google Sheet telah dikonfigurasi terus di dalam `index.html` dan `apps-script/Code.gs`.

ID Google Sheet semasa:

```text
1bTTSrnln20rPn0jaYXJSvhhBVRy79eKRKOrWcaE8ij0
```

URL Apps Script semasa:

```text
https://script.google.com/macros/s/AKfycbzE51nEKdafOHx_zXF5ijMQZuRhE89a272iBSNeGuuLWEoXyhu3Wt14drU1QWVZ1VM1/exec
```

CSV Kelas dan Nama Murid semasa:

```text
https://docs.google.com/spreadsheets/d/e/2PACX-1vTDbPnrCV26UecMxXMCJNsIFtBvMPlpRcKWTlTnCup73TopyQBbyMqDJQNRkaHfnl1kMgha8Sb5-aQF/pub?gid=0&single=true&output=csv
```

CSV Subjek semasa:

```text
https://docs.google.com/spreadsheets/d/e/2PACX-1vTDbPnrCV26UecMxXMCJNsIFtBvMPlpRcKWTlTnCup73TopyQBbyMqDJQNRkaHfnl1kMgha8Sb5-aQF/pub?gid=1032463980&single=true&output=csv
```


## Nota Penting

- Selepas mengubah `Code.gs`, deploy Apps Script sebagai versi baharu.
- Jika dashboard tidak memaparkan data terkini, refresh laman web.
- Untuk penggunaan sebenar, pastikan Google Sheet sumber dropdown telah dipublish sebagai CSV.


## Konfigurasi Semasa

```js
const SHEET_ID = "1bTTSrnln20rPn0jaYXJSvhhBVRy79eKRKOrWcaE8ij0";
const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbzOQ80BJ6Go3peiM8MnJ4jOT6iX6L0k9T6Yyx-4c4BKPyUM8TfzMyZK-xTmO8Re1KTG/exec";
const STUDENT_SHEET_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vR872M0OSHSqTDQc-x6-9MrfKYxv7WxmgtFezMqzU7eJvpWNmufJ00DgEOUC3C2OPbgSSXnVDzhaTU6/pub?gid=0&single=true&output=csv";
const SUBJECT_SHEET_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vR872M0OSHSqTDQc-x6-9MrfKYxv7WxmgtFezMqzU7eJvpWNmufJ00DgEOUC3C2OPbgSSXnVDzhaTU6/pub?gid=2122786713&single=true&output=csv";
```
