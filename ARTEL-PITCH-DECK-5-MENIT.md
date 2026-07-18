---
marp: true
theme: default
paginate: true
size: 16:9
title: "ARTEL — Pitch Deck 5 Menit"
description: "Pitch hackathon ARTEL, ROSCA Protocol on Stellar"
---

<!--
DECK UTAMA: 8 slide / 5 menit
Bahasa: Indonesia
Format: Marp-compatible Markdown
-->

![width:150px](frontend/public/artel-logo.png)

# ARTEL

## Arisan tanpa bendahara yang memegang dana.

**ROSCA Protocol di Stellar Soroban**

`Collateralized` · `On-chain` · `Productive`

<!--
WAKTU: 00:00–00:20

CATATAN PRESENTER:
"Bayangkan sebuah arisan yang tetap terasa sederhana seperti arisan keluarga, tetapi tidak ada satu orang pun yang memegang seluruh uangnya. Tidak ada bendahara yang bisa kabur, tidak ada catatan yang bisa diubah diam-diam. Itulah ARTEL: protokol arisan on-chain yang dibangun di Stellar."

VISUAL:
Logo ARTEL besar, latar gelap, satu kalimat utama. Jangan jelaskan fitur dulu.
-->

---

# Arisan bekerja—sampai kepercayaan gagal.

| | Masalah | Dampak |
|---|---|---|
| 🏃 | **Risiko kabur** | Pemenang atau bendahara membawa dana tanpa jaminan |
| 💤 | **Dana menganggur** | Modal menunggu berbulan-bulan tanpa produktivitas |
| 📋 | **Catatan manual** | Pembayaran dan pemenang sulit diaudit |
| 🔒 | **Lingkaran terbatas** | Hanya bisa berjalan dengan orang yang sudah dikenal |

> **Satu kegagalan manusia dapat merusak seluruh pool.**

<!--
WAKTU: 00:20–00:55

CATATAN PRESENTER:
"Arisan adalah mekanisme tabungan komunitas yang sudah bertahan lintas generasi. Masalahnya bukan pada konsep arisannya, tetapi pada titik kegagalan manusianya. Dana biasanya dipegang satu orang, pencatatan masih manual, uang tidak produktif, dan pesertanya terbatas pada lingkaran yang sudah saling percaya. Ketika kepercayaan itu gagal, seluruh kelompok ikut menanggung kerugian."

VISUAL:
Empat kartu masalah. Gunakan satu warna merah untuk risiko, warna netral untuk tiga masalah lainnya.
-->

---

# Masalahnya bukan arisan. Masalahnya adalah **custody**.

| Arisan tradisional | ARTEL |
|---|---|
| Satu orang memegang dana | Smart contract menyimpan dan mengatur dana |
| Komitmen dijaga kepercayaan | Komitmen dijaga collateral |
| Aturan bisa berubah | Aturan dan transaksi tercatat on-chain |

## Default collateral

### `125% × iuran × (jumlah anggota − 1)`

**Kabur menjadi lebih mahal daripada tetap menyelesaikan arisan.**

<!--
WAKTU: 00:55–01:30

CATATAN PRESENTER:
"Insight utama kami sederhana: kita tidak perlu menghilangkan kepercayaan sosial, kita hanya perlu menghilangkan custody dari satu manusia. Di ARTEL, smart contract memegang dana dan menjalankan aturan. Setiap anggota menyetor collateral default 125 persen dari sisa komitmennya. Secara ekonomi, kabur menjadi lebih mahal daripada tetap menyelesaikan seluruh ronde."

AKURASI:
Formula mengikuti implementasi contract:
contribution × (max_members − 1) × collateral_ratio_bps / 10.000.
-->

---

# Tiga lapis solusi ARTEL

### 01 — Commitment

Collateral default **125%** mengamankan kewajiban setiap anggota.

### 02 — Automation

Join, kontribusi, pemilihan pemenang, payout, dan klaim akhir tercatat di Soroban.

### 03 — Productivity

Collateral disuplai ke **Blend Protocol**. Hasil panen dibukukan **75% untuk anggota** dan **25% untuk pot gacha pool**.

**MVP fee: 0%**

<!--
WAKTU: 01:30–02:05

CATATAN PRESENTER:
"ARTEL bekerja dengan tiga lapis. Pertama, collateral untuk menjaga komitmen. Kedua, smart contract untuk mengotomatisasi aturan dan membuat seluruh transaksi dapat diaudit. Ketiga, collateral tidak hanya terkunci; collateral disuplai ke Blend Protocol. Ketika yield dipanen, kontrak membukukan 75 persen untuk anggota dan 25 persen untuk pot gacha berbasis reputasi. Pada MVP ini biaya admin adalah nol."

PENTING:
Jangan menyebut DEX yield, iuran bulanan masuk Blend, atau annual vault sudah terdanai.
Implementasi saat ini hanya menyuplai collateral ke Blend.
-->

---

# Satu alur, dari membuat pool sampai klaim

```text
Buat Pool
    ↓
Gabung = Collateral + Iuran Ronde 1
    ↓
Admin Memulai Pool
    ↓
Semua Anggota Membayar Tiap Ronde
    ↓
Admin Memicu Pemilihan Pemenang On-chain
    ↓
Pemenang Klaim Payout
    ↓
Pool Selesai → Anggota Klaim Collateral + Yield
```

## Demo langsung: `/dapp/pools`

<!--
WAKTU: 02:05–03:10 — ALOKASI DEMO 65 DETIK

CATATAN PRESENTER:
"Sekarang saya tunjukkan alurnya. Pengguna menghubungkan Freighter, membuka daftar pool, lalu melihat state pool langsung dari kontrak. Saat join, pengguna membayar collateral dan iuran ronde pertama dalam satu transaksi. Setelah pool penuh, admin memulai pool. Semua anggota tetap membayar setiap ronde, termasuk anggota yang sudah pernah menang. Pemenang mencairkan payout-nya sendiri, dan setelah pool selesai setiap anggota dapat mengklaim collateral serta yield."

URUTAN DEMO:
1. Buka daftar pool dan tunjukkan status on-chain.
2. Masuk ke detail pool 0.
3. Tunjukkan participant, round, pool funds, dan Blend staked.
4. Tunjukkan tombol transaksi dan tautan Stellar Expert.

FALLBACK JIKA WALLET/RPC BERMASALAH:
Gunakan pool read-only. Jangan memaksakan transaksi live.
-->

---

# Dibangun native di Stellar

```text
Freighter · Albedo · xBull · Lobstr
                  │
                  ▼
        Next.js dApp + EN/ID
                  │
                  ▼
       Arisan Contract — Soroban
          │          │          │
          ▼          ▼          ▼
       XLM SAC     Blend      Yield Vault
       transfer   collateral  tickets/gacha
```

- **Soroban + Rust** untuk aturan finansial
- **Blend Protocol** untuk collateral produktif
- **Stellar Expert** untuk verifikasi transaksi
- **Pull-based claim**: pengguna mencairkan haknya sendiri

<!--
WAKTU: 03:10–03:45

CATATAN PRESENTER:
"Kami memilih Stellar karena settlement cepat, biaya rendah, dan composability Soroban. Frontend mendukung empat integrasi wallet, sementara transaksi inti berjalan di arisan contract. XLM SAC menangani transfer token, collateral disuplai ke Blend, dan yield vault mencatat partisipasi serta tiket gacha. Payout menggunakan pull-based claim, sehingga pengguna sendiri yang mengotorisasi pencairan haknya."

PENTING:
Freighter sudah divalidasi paling jauh. Tiga wallet lainnya sudah memiliki integration path, tetapi belum diuji sedalam Freighter.
-->

---

# Bukan sekadar konsep—sudah berjalan di Testnet

| **6** | **11/11** | **4/4** |
|:---:|:---:|:---:|
| Pool on-chain | Contract tests lulus | WASM builds berhasil |

| **11** | **68** | **EN + ID** |
|:---:|:---:|:---:|
| Halaman dApp | Chromium E2E lulus | Antarmuka bilingual |

**Kontrak aktif · Blend position on-chain · Transaksi dapat diverifikasi**

<!--
WAKTU: 03:45–04:25

CATATAN PRESENTER:
"ARTEL bukan sekadar mockup. Saat ini ada enam pool pada kontrak Testnet aktif. Sebelas smart contract test lulus, empat contract berhasil dibangun menjadi WASM, dan frontend memiliki sebelas halaman dApp. Pada verifikasi terbaru, 68 pengujian Chromium lulus tanpa kegagalan dan antarmuka tersedia dalam bahasa Inggris serta Indonesia. Posisi collateral di Blend dan transaksi kontrak dapat diperiksa langsung melalui Stellar Expert."

SUMBER INTERNAL:
- Stellar Testnet get_pool_count: 6
- cargo test: 11 passed
- stellar contract build: 4 contracts
- Playwright Chromium: 68 passed, 6 skipped
-->

---

# Kami mengubah **trust sosial** menjadi **trust yang dapat diverifikasi**.

## Hari ini

MVP Testnet dengan pool, collateral, payout, Blend, dan gacha tickets.

## Berikutnya

1. Sinkronisasi annual vault dan distribusi yield
2. Randomness mainnet-grade + audit keamanan eksternal
3. Pilot bersama komunitas arisan dan koperasi
4. Deploy ke Stellar Mainnet

### Bantu kami membawa arisan dari grup WhatsApp ke Stellar.

**ARTEL — Arisan, On-Chain.**

<!--
WAKTU: 04:25–05:00

CATATAN PRESENTER:
"Visi kami bukan mengganti budaya arisan. Kami ingin mempertahankan kekuatan komunitasnya, sambil mengganti kepercayaan buta dengan aturan yang dapat diverifikasi. Setelah MVP Testnet ini, fokus kami adalah menyelesaikan wiring annual vault, meningkatkan randomness dan audit keamanan, menjalankan pilot komunitas, lalu menuju Mainnet. ARTEL membawa mekanisme tabungan paling familiar di Indonesia ke infrastruktur finansial global Stellar. ARTEL: arisan, on-chain."

AKHIRI, JANGAN MENAMBAH PENJELASAN.
-->

---

<!-- _class: lead -->

# Slide Cadangan

## Untuk Q&A — tidak masuk durasi 5 menit

---

# Q&A teknis: apa yang sudah ada, apa yang berikutnya?

| Area | Sudah berjalan | Berikutnya |
|---|---|---|
| ROSCA | Create, join, contribute, winner, payout, final claim | Audit edge case pool besar |
| Collateral | Supply/withdraw melalui Blend | Validasi yield lebih panjang |
| Gacha | Ticket berdasarkan timing dan streak | Wiring dana annual vault |
| Randomness | Seed dari ledger + entropy counter | Commit–reveal atau oracle/VRF |
| Wallet | Freighter tervalidasi; 3 integration path tambahan | Uji penuh Albedo, xBull, Lobstr |
| Network | Stellar Testnet | External audit lalu Mainnet |

<!--
CATATAN:
Gunakan slide ini jika juri bertanya tentang keterbatasan teknis.
Jawab jujur: contract sudah berfungsi sebagai MVP, tetapi randomness dan annual vault masih perlu hardening sebelum Mainnet.
-->

---

# Kontrak aktif — Stellar Testnet

| Komponen | Contract ID |
|---|---|
| Arisan Contract | `CBVWEP...PEQSN` |
| Yield Vault | `CA65HU...WLIR7` |
| XLM SAC | `CDLZFC...GCYSC` |
| Blend Pool | `CCEBVD...44HGF` |

- Explorer: `https://stellar.expert/explorer/testnet`
- Repository: `https://github.com/Arisan-Stellar/artel`
- dApp: `https://artel-protocol.vercel.app/`

<!--
CATATAN:
Gunakan jika juri meminta bukti deployment atau ingin memindai alamat kontrak.
Alamat lengkap tersedia pada halaman CTA aplikasi dan README repository.
-->
