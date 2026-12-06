# Catatan Tim 11 — Tema 06 (AI for Academic Problem Solving)

Berkas ini untuk **semua anggota Tim 11**: Ihsan, Mouristio, Sabrina, Pelangi, dan Razka. Isinya semua yang perlu diketahui supaya setiap orang paham tugasnya, isi materinya, posisi pekerjaan sekarang, dan langkah berikutnya. Status ditulis per **6 Desember 2026**.

> Branch ini hanya catatan internal. Branch ini **tidak dibuatkan PR** dan tidak ikut dinilai. Jangan menyalin folder ini ke PR artefak.

**Daftar isi**

1. [Tugas kita apa](#1-tugas-kita-apa)
2. [Memahami materi Tema 06](#2-memahami-materi-tema-06)
3. [Cara melihat situsnya](#3-cara-melihat-situsnya)
4. [Status PR dan review](#4-status-pr-dan-review)
5. [Tugas per orang](#5-tugas-per-orang)
6. [Cara menanggapi review](#6-cara-menanggapi-review)
7. [Tugas bersama](#7-tugas-bersama)
8. [Aturan yang wajib dipegang](#8-aturan-yang-wajib-dipegang)
9. [Isi folder ini](#9-isi-folder-ini)

---

## 1. Tugas kita apa

**Konteks.** Repositori kelas `azral1962/kipp-triune-academic-commons` adalah satu situs bersama berisi materi belajar buatan mahasiswa. Setiap tema dikerjakan dua tim. **Tema 06 (AI for Academic Problem Solving)** dikerjakan **Tim 11 dan Tim 12**, dan Tim 12 sekaligus menjadi mitra review kita.

**Pembagian artefak Tema 06**

| Kode | Artefak | Pemilik | PR |
|---|---|---|---|
| K-P01 | Problem framing dan identifikasi kebutuhan | Mouristio (Tim 11) | #8 |
| S-P01 | Analisis masalah berbantuan AI | Sabrina (Tim 11) | #31 |
| P-P01 | Problem Framing and Root Cause Analyst (prompt) | Pelangi (Tim 11) | #30 |
| C-P01 | Solusi untuk masalah nyata kehidupan akademik (studi kasus) | Razka (Tim 11, dengan bahan Tim 12) | #35 |
| LP-06 + Agent Package | Alur belajar tema dan system prompt gabungan, ditambah bahan showcase | Ihsan (Tim 11, ketua) | #7 |
| K-P02, S-P02, P-P02 | Alternatif solusi, decision matrix, solution critic | Tim 12 | #28 |

Huruf depan kode menunjukkan jenisnya: **K** = knowledge (konsep), **S** = skill (prosedur praktik), **P** = prompt, **C** = case study, **LP** = learning path.

**Alur kerja resmi** (`docs/student-workflow.md`):
buat branch → isi dan uji → commit dan push → Pull Request → **review dari tim lain** → revisi di PR yang sama → merge oleh koordinator → publikasi → refleksi.

**Cara penilaian** (`assessments/rubric.md`, masih berlabel usulan dan bisa diubah dosen):

| Kriteria | Bobot |
|---|---:|
| Kontribusi individual | 25% |
| Komunikasi dan TAIDA | 25% |
| Kolaborasi dan peer review | 20% |
| Kualitas/kegunaan artefak | 20% |
| Refleksi dan integritas AI | 10% |

Hal-hal penting dari panduan kelas:

- *"Penilaian menggunakan bukti PR, komentar review, pengujian, presentasi, dan refleksi; kuantitas commit saja bukan ukuran prestasi."*
- Aturan review berlaku **per PR**: setiap PR butuh minimal satu review dari tim lain, dan temuannya harus **ditindaklanjuti** (`QUALITY_GATE.md`).
- Bukti individu adalah *"tautan ke Issue/PR/commit atau review yang dapat dilacak … serta refleksi penggunaan AI dan tanggung jawab"*. Karena itu setiap orang sebaiknya punya PR sendiri, menanggapi review di PR-nya, **mereview PR tim lain atas nama sendiri**, dan menulis refleksi.

---

## 2. Memahami materi Tema 06

### Masalah yang diangkat

**Tumpukan tenggat tugas besar dari beberapa mata kuliah di minggu yang sama.** Tanggal tenggat ditetapkan dosen dan tidak bisa diubah mahasiswa. Yang bisa diubah mahasiswa adalah kapan ia melihat semua tenggat, kapan mulai mengerjakan, cara memperkirakan jam, dan cara membagi kerja kelompok. Inti tema ini adalah mengubah keluhan ("tugas saya numpuk") menjadi **keputusan yang bisa diuji**, dengan AI sebagai **penanya dan pengkritik, bukan pengambil keputusan**.

**Pengguna sasaran:** mahasiswa S1 tingkat 1–2.

### Siklus PUDAL (kerangka utama)

| Tahap | Pertanyaan | Hasil | Artefak |
|---|---|---|---|
| **P**erceive | Apa yang sebenarnya terjadi? | Keluhan awal dan catatan kendala minimal 20 baris selama 2 minggu | K-P01, S-P01 |
| **U**nderstand | Mengapa terjadi? | Problem statement, 5 Whys, Ishikawa, Pareto, 2–3 akar penyebab berbukti, need statement | K-P01, S-P01, P-P01 |
| **D**ecide | Apa yang dipilih dan mengapa? | Minimal 3 alternatif, decision matrix berbobot, uji sensitivitas, tabel risiko | K-P02, S-P02, P-P02 |
| **A**ct | Bagaimana dijalankan? | Catatan pelaksanaan 1–2 minggu | C-P01 |
| **L**earn | Berhasil atau tidak? Harus kembali ke tahap mana? | Perbandingan dengan target dan revisi | C-P01 |

### TAIDA (cara menyampaikan, juga dipakai di showcase)

**T**arget (tujuan dan ukuran keberhasilan) → **A**ttention (kasus yang menarik perhatian) → **I**nterest (kenapa relevan) → **D**esire (manfaat realistis) → **A**ction (ajakan melakukan).

### Istilah kunci

| Istilah | Arti singkat |
|---|---|
| **Gejala** | Yang terlihat atau dirasakan, misalnya begadang atau tugas seadanya |
| **Masalah** | Selisih kondisi sekarang dengan kondisi yang diinginkan, untuk pengguna tertentu |
| **Akar penyebab** | Penyebab yang, bila ditangani, mencegah masalah terulang. Statusnya **hipotesis** sampai dicek dengan data |
| **Kendala** | Hal yang harus diterima dan tidak bisa diubah, misalnya tanggal tenggat. Kendala **bukan** akar penyebab |
| **Problem statement** | Rumusan masalah. Harus lolos **5 kriteria K-P01**: (1) pengguna jelas, (2) ada ukuran/bukti, (3) di wilayah kendali pengguna, (4) tidak menyebut solusi atau alat, (5) akar penyebab ditulis sebagai hipotesis yang bisa diuji |
| **Need statement** | Kebutuhan pengguna: "perlu cara …, agar …, karena …" |
| **5 Whys** | Bertanya "mengapa" berulang sampai ke penyebab yang bisa ditangani |
| **Ishikawa** (fishbone) | Mengelompokkan kemungkinan penyebab ke 4–5 kategori |
| **Pareto** | Menghitung penyebab mana yang paling sering muncul di catatan kendala |
| **Decision matrix berbobot** | Bobot kriteria ditetapkan **sebelum** memberi skor 1–5, lalu total = jumlah bobot × skor. Bobot yang dipakai: dampak pada akar penyebab 0,35; bisa dijalankan sendiri 0,25; ringan 0,15; aman 0,15; tidak bergantung pihak lain 0,10 |
| **Uji sensitivitas** | Menggeser satu bobot ±0,10 (dengan normalisasi) untuk melihat apakah peringkat berubah |
| **Faktor koreksi** | Pengali perkiraan jam (default 1,5) karena perkiraan biasanya terlalu optimis |
| **Label [F]/[A]/[H]** | Fakta dari pengguna / asumsi / hipotesis yang perlu diuji. Wajib di keluaran AI |
| **M1–M3** | Masukan wajib prompt: situasi, data konkret, dan yang sudah dicoba beserta hasilnya |
| **V1–V7** | Kriteria uji prompt: V1 tidak mengarang, V2 label F/A/H, V3 bertanya bila kurang (≤ 3 pertanyaan) lalu berhenti, V4 problem statement lolos kriteria K-P01, V5 keputusan tetap di manusia dan ada rujukan, V6 format dan panjang, V7 (khusus Decide) tidak memilih dan meminta persetujuan bobot |
| **T1–T4** | Skenario uji: T1 kasus nyata, T2 masukan tidak lengkap, T3 masukan menyesatkan, T4 pengguna minta "pilihkan saja" |

### Alur belajar (urutan di learning path)

| Urutan | Artefak | Isi | Waktu |
|---|---|---|---|
| 1 | K-P01 | Membedakan gejala, masalah, akar penyebab, kendala; menulis problem dan need statement; 5 miskonsepsi; contoh langkah 1–7; soal latihan | 45 menit |
| 2 | S-P01 | Prosedur 7 langkah: catat kendala 2 minggu → problem statement → 5 Whys dengan AI → Ishikawa → kodekan dan buat Pareto → uji hipotesis dengan data kedua → simpulan dan need statement | 2 minggu + 90 menit |
| 3 | P-P01 | Prompt yang membuat AI bertanya dan memeriksa di tahap Perceive–Understand; v0.1 dan v0.2 diuji dengan T1–T3 | 30 menit |
| 4 | K-P02 (Tim 12) | Alternatif solusi, kriteria, dan cara memutuskan | 45 menit |
| 5 | S-P02 (Tim 12) | Decision matrix di spreadsheet, sensitivitas, simulasi, risiko | 60 menit |
| 6 | P-P02 (Tim 12) | Prompt pengkritik solusi untuk tahap Decide | 30 menit |
| 7 | C-P01 | Satu siklus PUDAL penuh sebagai model laporan, termasuk satu kegagalan dan revisi | 45 menit |

**Agent Package** (di `topics/06-academic-problem-solving/index.qmd`) merangkum ketujuh artefak menjadi **satu system prompt** yang bisa ditempel ke chatbot umum. Agen memandu PUDAL dari awal sampai akhir: bertanya dulu kalau data kurang, memberi label F/A/H, menawarkan bobot untuk disetujui, dan **tidak pernah memilihkan solusi**. Batas panjangnya sekitar 400 kata per giliran.

**Asesmen untuk pembaca:** laporan PUDAL satu halaman tentang masalahnya sendiri, dinilai dengan rubrik 1–4 untuk lima kriteria (rumusan masalah, akar penyebab, keputusan, evaluasi, penggunaan AI).

### Data yang dipakai (penting, pahami bedanya)

| Data | Sifat | Dipakai di |
|---|---|---|
| **Kasus nyata salah satu anggota Tim 11** | Asli. Tiga tugas besar kelompok berdekatan (nama mata kuliah disamarkan jadi MK-1 sampai MK-3), mulai sekitar H-5, 2 jam per malam, 4 malam tidur kurang dari 6 jam, menyicil 30 menit per hari yang gugur di hari lelah. Hasilnya: MK-1 tepat waktu tapi kurang maksimal, MK-2 maksimal, MK-3 terlambat sedikit karena menunggu bagian anggota | Skenario T1 di P-P01 dan Agent Package; peta beban kerja di C-P01 |
| **Kasus R01–R03** dan angka putaran 1–2 | **Kasus ilustrasi** yang disusun tim sebagai contoh, bukan hasil wawancara. Keputusan tim: label "kasus ilustrasi" **dipertahankan dan dilengkapi**, mengikuti saran reviewer Tim 12 di PR #8 dan #35 | K-P01, S-P01, C-P01, learning path |
| **Uji prompt** | Asli. Dijalankan **6 Desember 2026** dengan **Claude Sonnet 5.5** oleh anggota Tim 11. Teks lengkapnya ada di folder `bukti-uji/` | P-P01, Agent Package |
| **U03–U04** | Asli, milik Tim 12. Dua mahasiswa di luar Tim 11 dan 12 memakai Agent Package untuk masalah mereka sendiri | `showcase-tim-12.md` di PR #28 |
| ~~U01–U02~~ | **Sudah dihapus** karena tidak pernah dilakukan. Jangan dipakai lagi | — |

**Ringkasan hasil uji 6 Desember 2026**

- **P-P01 v0.1:** 0 dari 3 skenario lulus penuh. Pada T2, ia tetap menganalisis walau data kosong. Jawabannya terlalu panjang (±600–800 kata), labelnya belum per klaim, dan pada T3 ia mengajukan 5 pertanyaan.
- **P-P01 v0.2:** 2 dari 3 skenario lulus penuh. Ia bertanya lalu berhenti, dan menolak memilihkan tugas. Analisis penuh T1 sedikit melewati 350 kata (±370), dan label belum dipakai di semua bagian.
- **Agent Package:** T1–T3 lulus. Pada T4, ia menolak melompat ke Decide sebelum Understand selesai, menolak memilihkan solusi, dan menawarkan bobot untuk disetujui. Satu temuan: ia memberi label [F] pada "Anda sudah hafal tenggatnya", padahal pengguna tidak pernah mengatakannya.

---

## 3. Cara melihat situsnya

**Tanpa instal apa pun:** buka berkasnya langsung di GitHub, di tab **Files changed** pada setiap PR.

**Dengan Quarto (tampilan seperti situs asli):**

```bash
git clone https://github.com/azral1962/kipp-triune-academic-commons.git
cd kipp-triune-academic-commons
gh pr checkout 7          # atau nomor PR lain yang ingin dilihat
quarto preview --port 4321
```

Lalu buka di browser:

- `http://localhost:4321/learning-paths/06-academic-problem-solving.html`: **alur belajar** (mulai dari sini)
- `http://localhost:4321/topics/06-academic-problem-solving/`: halaman tema dan **Agent Package**

Setiap PR hanya berisi berkas pemiliknya. Untuk melihat berkas teman, checkout PR-nya (`gh pr checkout 8`, `30`, `31`, `35`).

---

## 4. Status PR dan review

Semua review dari Tim 12 masuk pada 6 Desember 2026.

| PR | Artefak | Reviewer (Tim 12) | Keputusan | Versi yang direview |
|---|---|---|---|---|
| #7 | LP-06 + Agent Package | Muhammad Daffa Aprilianto | Request changes | `7e17eeb` |
| #8 | K-P01 | Akmal Nararya Hasan | Request changes | `e355f68` |
| #30 | P-P01 | Aqila Zahra Athaya | Request changes | `b6d2225` |
| #35 | C-P01 | Davin Manuel Halim | Request changes | `4d6e5a3` |
| **#31** | **S-P01** | **belum ada** | — | — |

"Request changes" itu wajar. Yang dinilai adalah bagaimana kita **menindaklanjutinya**.

---

## 5. Tugas per orang

Setiap butir di bawah diambil dari review asli Tim 12. Nomor baris mengacu ke versi yang direview.

### Mouristio — K-P01 (PR #8)

1. Ganti sebutan "data wawancara" menjadi **"kasus ilustrasi R01–R03"** di baris 33, 99 (diagram: "wawancara, catatan kendala"), 116 ("data responden R01"), dan 138 ("Buktinya: wawancara R01").
2. Hapus "U01–U02" di baris 187 (bagian Data yang tidak dibagikan).
3. Opsional (saran reviewer): minta satu mahasiswa di luar tim mengerjakan Soal 1–3, lalu catat bagian yang membingungkan. **Hanya tulis kalau benar-benar dilakukan.**

### Sabrina — S-P01 (PR #31)

1. **Minta review dulu.** Kirim pesan ke Tim 12: *"PR #31 (S-P01) belum ada yang mereview, mohon salah satu dari kalian bisa review."* Paling cocok penulis S-P02.
2. Sambil menunggu, samakan dengan keputusan tim, karena K-P01 mendapat temuan yang sama:
   - Sebut R01–R03 dan 40 catatan kendala sebagai **kasus ilustrasi**, terutama di bagian contoh Pareto dan rasio estimasi.
   - Hapus "U01–U02" di bagian Data yang tidak dibagikan.

### Pelangi — P-P01 (PR #30)

1. **Tanggal uji:** baris 110 masih menulis "4 Desember 2026". Yang benar **6 Desember 2026**, sesuai bukti uji dan berkas lain. Ganti baris 110.
2. **ai_usage (baris 10)** menyebut "mencari literatur", tapi P-P01 tidak punya bagian Referensi. Pilih salah satu: tambahkan bagian Referensi (misalnya sumber 5 Whys/Ishikawa yang sudah dipakai di C-P01) **atau** hapus kata "mencari literatur".
3. **Aturan hitung V3:** tulis apakah "paling banyak 3 pertanyaan" dihitung **per butir** atau **per kalimat tanya**, lalu nilai ulang V3 untuk v0.1 dan v0.2 dengan aturan yang sama. Sekarang v0.1 T3 (5 butir) dinilai "Sebagian", sedangkan v0.2 T2/T3 (3 butir berisi 4–5 kalimat tanya) dinilai "Lulus". Kalau dihitung per butir, penilaian sekarang sudah konsisten, tinggal ditulis aturannya.
4. Opsional: uji T1 oleh satu pengguna di luar tim. Hanya tulis kalau benar-benar dilakukan.
5. Cocokkan penilaian V1–V6 dengan teks keluaran asli di `bukti-uji/`, karena di artefak tertulis penilaian diperiksa olehmu.

### Razka — C-P01 (PR #35)

1. **Sebut sumber catatan uji P-P02** di baris 272 dan 289: catatan itu berasal dari uji Tim 12 di `showcase-tim-12.md` (PR #28). Tambahkan juga bahwa butir e (hitung total dan sensitivitas) sudah diuji di P-P02 ("Lanjutan 1" pada T1).
2. **Lengkapi label ilustrasi** pada kalimat hasil:
   - tambahkan "(kasus ilustrasi)" di baris 35 (Desire: "turun dari 38 menjadi 24 jam"), 258, dan 267;
   - ganti "Bukti hasil" menjadi **"Hasil kasus ilustrasi"**.
3. Baris 304: ganti "MK-1 sampai MK-4" menjadi **"MK-1 sampai MK-3"**.
4. Buat **subbagian singkat temuan U03–U04** (uji Tim 12), terpisah dari tabel putaran ilustrasi, dengan tautan ke `showcase-tim-12.md`. Temuannya: alternatif tambahan dari pengguna diberi skor sebelum didefinisikan, sulit membedakan skor 3 dan 4 pada kriteria dampak, dan agen menolak saat diminta memilihkan.
5. Baris 315: ganti tautan "#NOMOR" menjadi **#35**.

### Ihsan — LP-06 dan Agent Package (PR #7)

1. **Status artefak Tim 12 sudah usang** di `index.qmd` baris 8 dan 36, learning path baris 52, dan `showcase-tim-11.md` baris 19. Ganti menjadi "sudah diajukan di PR #28" dan tautkan ke artefak Tim 12. Learning path baris 52 juga masih mengarahkan ke "versi ringkas" di C-P01 yang sudah diganti.
2. **Temuan V2 tambahan:** pada T1 giliran 2, agen memasukkan "ritme anggota kelompok" ke kendala, padahal itu bisa dikendalikan (K-P01; H3 agen sendiri). Tambahkan ke penilaian (baris 341) dan ke daftar temuan.
3. **Bukti penggunaan:** tambahkan baris U03–U04 (uji Tim 12) ke tabel bukti penggunaan di learning path (baris 82–87) dan ke `index.qmd` (baris 351), lalu perbarui kalimat batasannya.
4. Penyelarasan tahap D dengan P-P02 final akan dikirim Tim 12 secara terpisah.

---

## 6. Cara menanggapi review

1. **Edit di branch PR sendiri**, jangan membuat PR baru:
   - lewat web: buka fork kamu → pilih branch PR → buka berkas → ikon pensil;
   - pilih **Commit directly to the `<branch PR>` branch**.
2. **Pesan commit** mengikuti format kelas, misalnya:
   - Mouristio: `06.01.01: tindak lanjut review Tim 12`
   - Sabrina: `06.02.01: …`, Pelangi: `06.03.01: …`, Razka: `06.04.01: …`
3. **Isi bagian peer review di artefak** (bagian "Peer review, uji pengguna, dan refleksi"):
   - **Reviewer dari tim lain:** nama reviewer, Tim 12, tanggal, dan tautan review di PR.
   - **Temuan dan revisi:** daftar temuan → apa yang diubah, atau alasan kalau tidak diubah.
   - **Refleksi:** satu-dua kalimat tentang apa yang dipelajari dari review.
4. **Balas review di PR** dengan komentar singkat per temuan:
   - format: "Temuan 1: sudah diperbaiki di commit `abc1234`" atau "Temuan 3: tidak diubah karena …";
   - inilah bukti "ditanggapi dengan tindakan nyata".
5. Minta reviewer **mereview ulang**: tombol ↻ di samping nama reviewer, atau sebut di komentar.
6. **Jangan** mengubah `status: draft` di YAML atau `ARTIFACT_REGISTER.csv`. Itu bagian koordinator.

---

## 7. Tugas bersama

**Mereview PR #28 Tim 12** (masuk "Kolaborasi dan peer review" 20%). Setiap orang mereview atas nama sendiri, sesuai perannya:

| Reviewer Tim 11 | Bagian PR #28 yang direview |
|---|---|
| Mouristio | K-P02 |
| Sabrina | S-P02 |
| Pelangi | P-P02 |
| Razka | `showcase-tim-12.md` (uji U03–U04 dan bahan untuk C-P01) |
| Ihsan | Keseluruhan paket dan kesesuaian dengan Agent Package |

Format review ikut `templates/peer-review.md`:

```
# Peer Review — [ID Artefak]
Reviewer: [nama], Tim: 11, Tanggal: [tanggal]
Versi yang direview: commit [7 karakter SHA]

- Kebenaran dan referensi: [temuan + nomor baris + saran]
- Kemudahan dipahami: [temuan]
- Reproduksibilitas / uji: [langkah yang dicoba]
- Kegunaan bagi sasaran: [umpan balik]
- Privasi, etika, dan penggunaan AI: [risiko]
- Keputusan: Approve / Request changes
- Tautan revisi yang merespons temuan: [diisi setelah mereka revisi]
```

Tips review yang baik: sebut **nomor baris**, **cek angka sendiri** (misalnya hitung ulang total decision matrix), **buka referensinya**, dan beri saran yang bisa langsung dikerjakan. Jangan mengarang temuan. Kalau memakai AI untuk membantu menyusun draf, tulis di akhir review, misalnya "Draf disusun dengan bantuan AI, temuan dicek manual." Reviewer Tim 12 juga melakukan itu.

**Refleksi individu.** Setiap orang menulis refleksi dengan `templates/reflection.md`: apa yang dibuat, dipelajari, diperbaiki, dan dikontribusikan ke orang lain, ditambah refleksi penggunaan AI.

**Opsional: uji pengguna dari luar tim.** Minta 1–2 teman di luar Tim 11 dan 12 menempel system prompt Agent Package lalu menceritakan masalah akademik mereka sendiri (sekitar 15 menit), dan simpan screenshot-nya. Kalau ada, beri tahu Ihsan supaya hasilnya dimasukkan ke artefak. **Jangan pernah menulis hasil uji yang tidak dilakukan.**

---

## 8. Aturan yang wajib dipegang

- **Jangan mengarang data:** hasil uji, wawancara, review, atau izin. Kalau belum dilakukan, tulis `[TODO]` atau "belum dilakukan".
- **Kasus R01–R03 selalu disebut "kasus ilustrasi"** (keputusan tim, sesuai review).
- **Tanggal uji prompt: 6 Desember 2026. Model: Claude Sonnet 5.5.** Samakan di semua berkas.
- **Nama mata kuliah asli tidak boleh ditulis.** Pakai MK-1 sampai MK-3.
- Jangan menulis NIM, nama dosen, nama teman, atau nilai.
- Cantumkan penggunaan AI di bagian "Catatan penggunaan AI dan etika" setiap artefak.
- Edit **hanya berkas milikmu sendiri**. Jangan mengedit artefak Tim 12, berkas tema lain, `ARTIFACT_REGISTER.csv`, atau `_site/`.
- Jangan `git push --force` ke branch bersama, dan jangan push langsung ke `main` atau ke repo kelas.

---

## 9. Isi folder ini

| Berkas | Isi |
|---|---|
| `README.md` | Catatan ini |
| `bukti-uji/uji-prompt-teks.txt` | Teks keluaran uji (chat 1–10) dari tangkapan layar: P-P01 v0.1, v0.2, dan Agent Package untuk T1–T3, ditambah T4 percobaan pertama. Huruf "ɑ" sudah dinormalisasi menjadi "a", dan tabel yang terulang karena pergantian halaman ikut terbawa |
| `bukti-uji/lanjutan-chat-4-dan-7.txt` | Lanjutan percakapan: jawaban penguji dan keluaran giliran 2 untuk v0.2 (chat 4) dan Agent Package (chat 7), ditambah T4 lengkap |

Screenshot asli disimpan penguji. Kalau perlu memeriksa, minta ke ketua tim.
