# Aduan Kerosakan UIDM

Fail dalam folder ini:
- index.html : borang aduan (pautan awam, tanpa log masuk)
- admin.html : senarai aduan untuk UIDM (log masuk emel dan kata laluan)
- config.js  : nilai Firebase (ISI DI SINI SAHAJA)
- firestore.rules : peraturan keselamatan pangkalan data

## 1. Firebase (sekali sahaja)
1. console.firebase.google.com > Add project.
2. Build > Firestore Database > Create database (production mode).
3. Project settings > Your apps > ikon Web (</>) > daftar app > salin nilai config ke config.js.
4. Build > Authentication > Get started > Sign-in method > aktifkan Email/Password.
5. Authentication > Users > Add user: masukkan emel dan kata laluan admin UIDM.
6. Firestore > Rules: tampal isi firestore.rules, TUKAR 'GANTI@pmm.edu.my' kepada emel admin tadi, klik Publish.

## 2. Hos (pilih satu)
Netlify (paling mudah): buka app.netlify.com/drop dan seret SELURUH folder ini.
Vercel: letak folder dalam repo GitHub, import di vercel.com, Deploy (tiada Build Command).

## 3. Selepas dapat pautan
Firebase > Authentication > Settings > Authorized domains > tambah domain hos anda.
- Borang awam : https://DOMAIN-ANDA/
- Halaman admin : https://DOMAIN-ANDA/admin.html

## Mod paparan dan gambar latar
- Butang di penjuru kanan atas menukar mod: Auto (ikut telefon), Siang, Gelap. Pilihan diingati pada peranti itu.
- Latar kepala halaman dan halaman ialah ilustrasi peralatan multimedia (PA, projektor, dron, speaker, mixer, mikrofon, sistem konferen).
- Gambar latar kepala halaman bertukar antara dua foto dalam folder images (latar-1.jpg dan latar-2.jpg).
  Untuk menukar foto, ganti dua fail itu dengan nama yang sama (disyorkan lebar 1200px ke atas), kemudian naikkan VERSI dalam sw.js.

## Status aduan (Selesai / Masih dalam proses)
- Pelapor: tab "Semak status" pada borang, masukkan nombor rujukan. Status ialah "Masih dalam proses" atau "Selesai".
- Admin: pilih status pada setiap aduan (Dalam proses / Selesai). Status pada borang pelapor dikemas kini serta-merta.
- Aduan baharu bermula sebagai "Dalam proses". Aduan lama berstatus Baru atau Dalam tindakan dikira sebagai Dalam proses.
- WAJIB tampal semula firestore.rules (ada peraturan baharu untuk koleksi "status"), tukar emel admin, kemudian Publish.
- Pelapor hanya boleh menyemak SATU aduan jika tahu nombor rujukannya. Mereka tidak boleh melihat senarai atau butiran aduan.

## Tindakan UIDM
- Pada halaman admin, setiap aduan ada ruang "Tindakan UIDM". Tulis tindakan dan klik "Simpan tindakan".
- Tindakan itu dipaparkan kepada pelapor pada tab "Semak status" di bawah status aduan. Jika belum diisi, kotak itu kekal kosong sehingga pegawai UIDM mengisinya.
- Tindakan boleh dilihat oleh sesiapa yang tahu nombor rujukan aduan, jadi JANGAN tulis maklumat peribadi (nombor telefon atau nama penuh) dalam ruang ini.
- Peraturan Firestore tidak berubah untuk ciri ini (admin sudah dibenarkan mengemas kini).

## Akses pegawai UIDM (supaya pegawai boleh mengisi Tindakan UIDM)
Setiap pegawai perlu DUA perkara: (1) akaun log masuk, (2) emel mereka disenaraikan dalam peraturan.
1. Firebase > Authentication > Users > Add user: masukkan emel dan kata laluan pegawai (huruf kecil).
2. Firebase > Firestore Database > Rules: dalam fungsi isPegawai(), tambah emel pegawai itu dalam senarai, contoh
   ['pegawai1@pmm.edu.my', 'pegawai2@pmm.edu.my']. Tukar GANTI-ADMIN@pmm.edu.my kepada emel pentadbir. Klik Publish.
3. Pegawai buka admin.html, log masuk, dan pada setiap aduan isi ruang "Tindakan UIDM" kemudian klik "Simpan tindakan".
- Pentadbir (isAdmin) boleh buat segalanya. Pegawai (isPegawai) boleh melihat aduan, menukar status, mengisi Tindakan UIDM dan memadam laporan; mereka tidak boleh mengubah maklumat pelapor.
- Padam laporan: klik "Padam laporan" pada kad aduan, kemudian sahkan "Ya, padam". Laporan dan status yang dilihat pelapor dipadam kekal. Muat turun CSV dahulu jika perlukan salinan.
- Dashboard menunjukkan emel akaun yang sedang log masuk dan siapa yang terakhir mengemas kini tindakan.
- Jika pegawai nampak "Akaun anda tiada kebenaran...", emel mereka belum ada dalam senarai atau Rules belum di-Publish.

## Keselamatan akaun (penting)
- Firebase membenarkan sesiapa mendaftar akaun dengan emel apa sahaja tanpa pengesahan. Jadi CIPTA akaun mohd_nasir@pmm.edu.my dan hasan@pmm.edu.my di Authentication > Users DAHULU sebelum Publish peraturan, supaya orang lain tidak dapat mendaftar emel itu dahulu.
- Selepas semua akaun dicipta, di Authentication > Settings > User actions, matikan "Enable create (sign-up)" jika pilihan itu ada. Dengan itu hanya akaun yang anda tambah sendiri melalui Add user boleh wujud.
- Jangan letak emel contoh atau emel yang belum didaftarkan dalam peraturan.
- Saat ini mohd_nasir@pmm.edu.my dan hasan@pmm.edu.my ialah PENTADBIR (akses penuh). Tiada pegawai biasa; lihat komen dalam firestore.rules untuk menambahnya.
