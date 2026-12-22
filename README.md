🏍️ PWK Master Lab 3D — Simulator Teknisi Karburator & Kalibrasi BBM

PWK Master Lab 3D adalah game/simulator pembelajaran interaktif berbasis 3D web dalam satu file HTML (pwk-master-lab-3d.html) yang dirancang untuk memahami cara kerja dan teknik tuning karburator jenis PWK (Flat-Slide) secara presisi—mulai dari pemilihan ukuran venturi, spuyer (Pilot Jet & Main Jet), jarum skep & posisi klip, pelampung & jenis BBM, hingga kecocokan spesifikasi mesin, CDI, dan diagnosis suara mesin secara real-time.

✨ Fitur Utama

1. Visualisasi 3D Interaktif & Mode Karbu Transparan (X-Ray)

Mode Isi Karbu Transparan (👁️ Isi Karbu: ON/OFF): Melihat langsung pergerakan skep (Black Coating V3, satin V2, atau kasar V1), pegas skep, jarum skep, main nozzle/emulsion tube, pilot jet, choke tarik, serta perbedaan lubang hawa lurus (V3) vs miring (V2/V1).

Aliran Udara & Atomisasi BBM:

Partikel biru cyan menunjukkan aliran udara melewati celah skep (venturi).

Partikel oranye yang berbalik arah menandakan efek ngorok / reversion saat vakum tidak ideal.

Kabut BBM berubah warna otomatis sesuai jenis bensin yang dipakai (Pertalite, Pertamax, Green 95, Turbo, Bensol).

Mangkuk Pelampung Transparan: Menampilkan pelampung twin-pontoon (Plastik / Kuningan), tinggi cairan BBM dinamis, serta animasi tetesan bensin keluar dari selang pembuangan saat terjadi banjir (overflow).

Blok Mesin 3D Animasi: Piston & setang seher bergerak mengikuti RPM, percikan busi, leher knalpot, dan warna unit CDI menyesuaikan tipe yang dipilih.

2. Spesifikasi Lengkap UMA Racing PWK (V1 / V2 / V3) & Multi-Merek

Pilihan merek: UMA Racing PWK, Keihin PWK Sudco, BRT Super Flow, Koso PWK, dan TDR Racing PWK.

Simulasi perbedaan generasi UMA V1, V2, dan V3:

V1: Skep lebih kasar & rawan tersendat saat lepas gas mendadak, lubang hawa miring.

V2: Skep halus, jarum 56,00 mm, lubang hawa miring, pelampung lebih rentan banjir.

V3: Skep Black Coating anti-macet, respon gas +20% lebih cepat, pelampung anti-banjir, lubang hawa lurus, jarum adjustable 60,22 mm.

Ukuran venturi 24 – 38 mm lengkap dengan tombol pasang spuyer bawaan dus UMA (24: 34/108, 28: 38/114, 30: 32/132, 32: 42/135, 34: 32/150, 36: 48/156).

Sizing Advisor Otomatis: Peringatan langsung apakah ukuran karburator KEGEDEAN (bawah ngempos/ngorok/boros), KEKECILAN (atas nahan), atau PAS untuk mesin yang dipilih.

3. Mesin Audio Waveguide DSP & Kamus Suara (11 Sampel)

Suara disintesis secara real-time (bukan rekaman statis) menggunakan Web Audio API (MotorcycleAudioDSP) dengan filter high-pass, EQ multi-band, kompresor, dan resonator pipa knalpot & corong intake:

3 Mode Knalpot: Standar (Adem), Racing Ngebas, dan Freeflow Brong.

Suara NGOK / NGOROK / SENDAWA: Modulasi getaran tenggorokan (uvula rattle) 26–54 Hz dengan pilihan mode Auto Campur, Ngorok, dan Sendawa, serta slider Getar Ngorok & pilihan akustik filter (Box Std, Open, Corong).

Detail Mekanis 4-Tak & 2-Tak: Ketukan klep IN/EX, celah klep/rantai keteng yang bisa diatur, getaran lidah membran & desis ring piston 2-Tak.

Gejala Tuning: Berdecis (skep PWK), Mbrebet (kebasahan/banjir), Nembak (backfire), dan Ngelitik (detonasi oktan rendah).

Dilengkapi Osiloskop real-time, 6 indikator LED gejala, Mode Boost HP, dan Kamus Suara (11 sampel edukatif).

4. Kalibrasi BBM, Pelampung & Telemetri Top Speed

5 Jenis BBM: Pertalite (RON 90), Pertamax (RON 92), Green 95 (E5), Pertamax Turbo (98), dan Bensol Avgas (102).

Pengaturan Tinggi Pelampung (14.0 – 24.0 mm) lengkap dengan gambar kaliper SVG, ukuran Valve Seat (1.8 / 2.2 / 2.5 mm), tipe pelampung (Plastik / Brass), dan kondisi jarum pelampung (Baru / Aus).

Telemetri langsung: RPM, HP, Torsi (Nm), Suhu, AFR, Debit PJ/MJ/Total/Valve (cc/m), Overflow, Konsumsi (km/L), serta status BANJIR / TEKOR / BOROS / IRIT / IDEAL.

Indikator Kecepatan (km/j) & Evaluasi Top Speed: Membandingkan estimasi top speed setelan saat ini terhadap standar spek motor (MANTAP, PAS, AGAK DROP, atau DROP PARAH) beserta alasan teknisnya.

5. Preset Motor, Misi Bengkel, Chop Busi & Grafik Dyno

6 Preset Mesin: Beat/Mio 115 Std, NJMX Blok Vixion 150 (Std Non-Porting) (default), Mio 58.5mm, Mio 63mm / Satria FU 66, Ninja R 150 / RX-King Port (2-Tak), dan Drag 200cc+ FFA.

Panduan Khusus NJMX Vixion 150 + CDI BRT Dual Band TR (Pertalite): Dilengkapi saklar TR-1 Biru (29–30° aman Pertalite) vs TR-2 Merah (34° wajib RON 92+) serta 2 tombol setelan instan (Standar Full PJ 38 / MJ 114 & Top Speed Mantap PJ 38 / MJ 120).

5 Misi Bengkel untuk melatih ketepatan tuning.

Chop Test Busi: Prediksi warna busi sesuai AFR gas penuh & kondisi detonasi.

Dyno Run: Grafik kurva HP & Torsi lengkap dengan garis perbandingan run sebelumnya.

📁 Struktur File

.
├── pwk-master-lab-3d.html   # Aplikasi utama (HTML, CSS, Three.js 3D & Audio DSP dalam 1 file)
└── README.md                # Dokumentasi & panduan penggunaan ini


Tip untuk GitHub Pages: Jika ingin link GitHub Pages langsung membuka aplikasi tanpa mengetik nama file, cukup salin atau ubah nama pwk-master-lab-3d.html menjadi index.html.

🚀 Cara Menjalankan & Memakai

Opsi A: Mainkan Langsung via GitHub Pages (Paling Mudah)

Upload file index.html (dari pwk-master-lab-3d.html) dan README.md ke repository GitHub kamu.

Masuk ke menu Settings → Pages.

Pada bagian Build and deployment, pilih Source: Deploy from a branch, pilih branch main dan folder / (root), lalu klik Save.

Tunggu 1–2 menit. Link aplikasi akan muncul di bagian atas halaman Pages dan siap dibagikan ke siapa saja!

Opsi B: Jalankan Secara Lokal di PC / Laptop

Download file pwk-master-lab-3d.html (atau klik Code → Download ZIP lalu ekstrak).

Klik dua kali file pwk-master-lab-3d.html agar terbuka di browser modern (Chrome, Edge, Firefox, atau Safari).

Pastikan ada koneksi internet saat membuka pertama kali untuk memuat library visual (Three.js, Tailwind CSS, dan Google Fonts).

🎮 Panduan Cepat Cara Menggunakan Simulator

Nyalakan Mesin & Suara:

Tekan tombol hijau ⚡ STATER di kiri bawah untuk menghidupkan mesin.

Tekan tombol 🔇 SUARA di kanan atas (atau otomatis aktif saat menekan Stater / Betot) untuk mengaktifkan audio WebGL/DSP. (Browser mewajibkan interaksi tombol pertama agar suara tidak diblokir.)

Kontrol Gas & Uji Respon:

Geser slider GAS (THROTTLE) untuk melihat bukaan skep, jarum, aliran udara/BBM, RPM, dan kecepatan km/j.

Tekan 🔥 BETOT! untuk menyentak gas cepat dan mendengar respon suara karbu/knalpot.

Tekan 🗣️ Tes Ngok untuk mencoba langsung suara ngorok/sendawa intake.

Kontrol Kamera 3D:

Desktop: Klik & seret untuk memutar kamera, scroll mouse untuk zoom, atau pilih sudut cepat (Utuh, Karbu, Mangkuk, Intake, Busi/CDI).

HP / Layar Sentuh: 1 jari untuk putar, 2 jari (pinch) untuk zoom, dan ketuk 2× di layar 3D untuk mereset kamera ke posisi Utuh.

Gunakan tombol 👁️ Isi Karbu: ON/OFF untuk beralih antara bodi utuh dan tampilan transparan (X-Ray).

Atur Karburator & Mesin (7 Tab Tuning):

Di PC tampil di panel kiri; di HP ketuk tombol 🔧 Tuning di bawah.

Urutan tab: Karbu → Spuyer → Jarum → BBM → Mesin → CDI → Misi.

Pantau Hasil & Diagnosis:

Di PC tampil di panel kanan; di HP ketuk ⛽ Data atau lihat ringkasan cepat di baris mini-HUD atas.

Gunakan 🎚️ MIXER untuk membuka Lab Suara V2, mengatur keseimbangan suara knalpot/ngorok/klep, serta memutar Kamus Suara (11 sampel).

Klik 🔌 Chop Busi untuk mengecek warna busi dan 📈 DYNO RUN untuk melihat grafik HP, Torsi, Top Speed, dan membandingkan hasil sebelum vs sesudah tuning.

📱 Install di HP & Build ke File .APK (Android)

Aplikasi ini sudah menyediakan tombol 📱 APK di pojok kanan atas untuk:

Mengaktifkan Mode Layar Penuh.

Mengunduh manifest.json untuk pemasangan cepat (PWA / Tambahkan ke Layar Utama).

Melihat dan menyalin perintah Capacitor + Android Studio untuk membungkus HTML menjadi file .apk:

mkdir pwk-app && cd pwk-app
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "PWK Master Lab 3D" "com.pwk.masterlab3d" --web-dir=www
mkdir www && cp ../pwk-master-lab-3d.html www/index.html
npx cap add android
npx cap copy
npx cap open android


🛠️ Catatan Teknis & Persyaratan

Browser yang disarankan: Google Chrome / Microsoft Edge / Safari versi terbaru dengan akselerasi WebGL aktif.

Perangkat tanpa WebGL: Jika WebGL tidak tersedia di perangkat lama, tampilan 3D akan memunculkan pesan fallback, tetapi seluruh panel tuning, kalkulasi BBM, dan mesin suara tetap bisa digunakan.

Audio di HP: Gunakan earphone atau aktifkan tombol 📱 Boost HP di dalam menu 🎚️ MIXER agar detail suara knalpot, klep, dan ngorok terdengar lebih tegas di speaker HP.

⚠️ Disclaimer Edukasi

Seluruh perhitungan HP, Torsi, AFR, konsumsi km/L, debit cc/menit, dan estimasi top speed (km/j) di dalam aplikasi ini adalah model simulasi pembelajaran untuk membantu memahami hubungan sebab-akibat saat menyetel karburator. Pada motor asli, hasil akhir tetap dipengaruhi kondisi fisik mesin (kebocoran manipol, ring piston, rasio gir, tekanan ban, bobot pengendara, cuaca/ketinggian). Selalu lakukan pengecekan busi (plug chop) atau dyno nyata untuk setelan balap/harian yang paling aman.

🤝 Kontribusi & Lisensi

Bebas digunakan, dipelajari, dimodifikasi, dan dibagikan untuk kebutuhan edukasi otomotif maupun komunitas mekanik. Silakan buka Issue atau Pull Request jika kamu ingin menambahkan preset motor, jenis spuyer, atau pengembangan fitur baru!
