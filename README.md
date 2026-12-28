# Legenda Naga Hitam

Game pendekar 3D kecil yang jalan di browser. Satu file HTML, tanpa install,
tanpa akun, tanpa iklan. Dibuat untuk dimainkan 10–15 menit sekali duduk,
di HP maupun PC.

Sungai di Desa Bambu sudah tiga musim tidak surut, dan orang-orang
menyalahkan naga yang tidur di puncak. Kapten Liem tidak percaya. Dia tetap
minta tolong — dan bayarannya, katanya, pedang dapurnya.

**Main di sini: https://mbahjito087-stack.github.io/legenda-naga-hitam/**

![Layar judul](assets/screenshot-3d-judul.png)

## Isinya apa saja

Empat zona yang bisa dijelajahi bebas: Desa Bambu, Hutan Roh, Tambang Baja
Hitam, dan Puncak Naga. Antar-zona ada gerbang batu kalau lagi malas jalan,
tapi jalan kaki biasanya lebih menguntungkan — ada peti, jebakan bambu, dan
papan pengumuman yang sebaiknya dibaca sebelum masuk hutan.

Musuhnya tidak sekadar mengejar. Mereka patroli, mengintai, lalu
ancang-ancang dulu sebelum menyerang — lingkaran merah di tanah itu
tandanya, dan itu kesempatanmu menghindar. Pemanah menjaga jarak dan
menembak dari jauh; algojo tambang menghantam tanah; yang lincah menerjang.
Di tiap zona ada satu musuh bernama yang memang layak dicari: Si Mata Satu
dari Dermaga, Janda Sungai yang Menunggu, Biksu Jenggot Besi, dan Penjaga
Gerbang Terakhir. Mereka menjatuhkan barang bagus. Selalu.

Naganya sendiri punya tiga fase. Di bawah 70% darah dia bangun dan memanggil
kawan; di bawah 35% sisiknya menyala dan dia mulai menerjang melintasi
arena. Jujur saja: fase terakhir memang susah. Bawa obat, dan jangan berdiri
di lingkaran merah.

![Gameplay](assets/screenshot-3d-gameplay.png)

## Soal barang dan menempa

Senjata jatuh dengan lima tingkat kelangkaan, dari yang biasa saja sampai
legendaris, masing-masing dengan imbuhan acak: serangan lebih besar, peluang
kritis, lari lebih kencang, menyerap darah, atau darah maksimum. Yang tidak
lebih bagus dari senjatamu sekarang otomatis dilebur jadi Baja Hitam, jadi
tidak ada loot yang benar-benar sia-sia. Pedang Sisik Naga Hitam hanya jatuh
dari naganya. Itu memang disengaja.

Menempa senjata pakai Baja Hitam hasil tambang. Kalau gagal, bahannya
hangus tapi senjatanya utuh — itu janji pandai besi desa, dan dia menepatinya.
Gagal tiga kali berturut-turut, tempaan berikutnya pasti berhasil.

## Cara main

| Aksi | PC | HP |
|---|---|---|
| Bergerak | WASD / tombol panah | Joystick kiri |
| Serang | Spasi / J | Tombol 斬 |
| Jurus 1/2/3 | 1, 2, 3 | Tombol jurus |
| Interaksi (peti, gerbang, tambang) | E | Tombol 手 |
| Minum obat | Q | Ketuk slot obat |
| Tempa senjata | F | Ketuk slot tempa |
| Putar kamera | Drag mouse | Geser layar |
| Zoom | Roda mouse | — |

Tiga pendekar yang bisa dipilih: Pendekar Pedang (pengawal karavan garam
yang pensiun), Penyihir Kabut (belajar mantra dari kitab basah, sebagian
halamannya hilang), dan Pendeta Tao (biara-nya bocor, katanya itu latihan
kesabaran).

## Catatan jujur

- Butuh internet saat pertama dimuat, karena Three.js diambil dari CDN.
- Di HP, resolusi render dibatasi dan turun sendiri kalau frame rate jeblok.
  HP kentang tetap bisa main, gambarnya saja yang sedikit lebih lunak.
- Progres tidak disimpan antar-sesi, kecuali catatan terbaikmu. Ini game
  sekali duduk, bukan game yang menuntutmu kembali tiap hari.
- Suara dibuat dari WebAudio, bukan file rekaman. Kecilkan volume kalau
  lagi di tempat umum; naganya berisik.

## Teknologi

Three.js (WebGL) dalam satu file `index.html`, tanpa build step. Dunia,
karakter, dan musuh semuanya dibangun dari primitif 3D dan kode — tidak ada
aset gambar eksternal selain screenshot di README ini.

Lisensi MIT. Pakai, ubah, sebarkan. Kalau menemukan bug, itu mungkin fitur
yang belum kami sadari.

Produk digital lain dari pembuatnya ada di
[lynk.id/mbahjito087](https://lynk.id/mbahjito087).
