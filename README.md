# HYP INTELEGENT

Platform analisa investasi pribadi (fase 1: saham Indonesia LQ45 + IDX80, plus indeks, kurs, komoditas, crypto). Semua gratis, semua angka dari sumber nyata, tidak ada data contoh.

| Lapisan | Teknologi | Lokasi |
|---|---|---|
| Frontend | Vite + React + TS + recharts | `web/` (Cloudflare Pages) |
| Fungsi server AI | Cloudflare Pages Function | `web/functions/api/ai.ts` |
| Database, login, penyimpanan | Supabase (Postgres + Auth, RLS pemilik tunggal) | `db/schema.sql` |
| Penarikan data + penjadwal | Python + GitHub Actions cron | `ingest/`, `.github/workflows/` |
| Mesin analisa | z-score tanpa bocor masa depan, analog sejarah, aturan peringatan, skor MEQI | `ingest/wab/engine/` |
| Lapisan AI | Gemini (utama), Groq/OpenRouter (cadangan), penjaga angka | `ingest/wab/ai/` |

## Langkah setup
Tutorial lengkap langkah demi langkah ada di `docs/TUTORIAL.md`. Ringkasnya:

1. **Supabase**: buat project gratis. SQL Editor → tempel isi `db/schema.sql` → Run.
   Authentication → Providers: matikan *Allow new users to sign up*. Authentication → Users → *Add user* (emailmu).
   Lalu di SQL Editor: `insert into app_owner select id from auth.users where email = 'emailmu@contoh.com';`
2. **FRED**: daftar gratis di fred.stlouisfed.org, minta API key.
3. **Gemini**: buat key baru di Google AI Studio (key lama yang ditempel di chat harus dicabut, lihat bawah).
4. **GitHub**: push repo ini. Settings → Secrets and variables → Actions, tambah:
   `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `FRED_API_KEY`, `GEMINI_API_KEY` (opsional: `GROQ_API_KEY`, `OPENROUTER_API_KEY`).
5. **Daftar anggota indeks**: isi `data/universe/LQ45.csv` dan `IDX80.csv` dari pengumuman BEI (format di `data/universe/README.md`). File sengaja kosong; tidak ada daftar karangan.
6. **Jalankan pertama kali**: tab Actions → jalankan manual `Ingest: mingguan`, `Ingest: bulanan`, lalu `Ingest: harian`, lalu `Ingest: berita`. Cek hasilnya di menu *Data Health*.
7. **Cloudflare Pages**: Connect to Git → build command `npm run build`, root directory `web`, output `dist`.
   Variables: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` (anon key saja). Secrets (untuk fungsi AI): `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `GEMINI_API_KEY`.
   Login lewat magic link; tambahkan URL Pages ke Supabase → Authentication → URL Configuration.

Service-role key hanya untuk GitHub Actions; jangan pernah masuk ke Cloudflare variables berawalan `VITE_`.

## Jadwal

| Workflow | Kapan (UTC) | Isi |
|---|---|---|
| ingest-hourly | tiap 3 jam | RSS, GDELT |
| ingest-daily | Senin–Jumat 11:30 | instrumen, anggota indeks, harga, FRED → hitung sejarah/peringatan/MEQI → ringkasan AI |
| ingest-weekly | Sabtu 20:00 | fundamental, aksi korporasi, World Bank |
| ingest-monthly | tanggal 3 | Shiller (1871–sekarang) |

GitHub menonaktifkan cron jika repo tidak aktif 60 hari; aktifkan lagi dari tab Actions.

## Status konektor (jujur)

Siap, tetapi **belum diuji terhadap sumber asli** (sandbox pembuatan tidak punya akses jaringan ke sumber data); parser dan mesin diuji dengan data sintetis di `ingest/tests` saja. Gagal akan terlihat di Data Health, bukan diisi data palsu:
Yahoo (harga, fundamental, aksi korporasi; tidak resmi), FRED, World Bank, Shiller, RSS, GDELT, daftar anggota indeks (CSV manual).

Belum ada: Bank Indonesia, BPS, laporan keuangan resmi IDX, data tata kelola (GCG), metrik bank (CAR/NPL/NIM/LDR). Makro Indonesia sementara diwakili proksi AS/global. Feed RSS di `ingest/config/feeds.yaml` bertanda `verified: false`; periksa URL-nya.

## Keterbatasan penting
- Skor MEQI memakai bobot/ambang awal (BRD bagian 4); belum diuji ke belakang. Valuasi memakai posisi harga 5 tahun sebagai proksi PER/PBV.
- Analog dan peringatan memakai indeks S&P 500 sebagai acuan (data 1871+), bukan IHSG; return harga, bukan return total.
- Ringkasan AI hanya merangkum angka hasil hitung; angka yang tidak ada di data ditandai "belum terverifikasi".
- Bukan nasihat investasi.

## Keamanan
API key Gemini yang sempat ditempel di chat **harus dicabut dan dibuat ulang** (AI Studio → API keys), lalu simpan hanya sebagai secret. Key tidak ada di repo ini.

## Lokal
```
cd ingest && pip install -r requirements.txt pytest && python -m pytest tests -q
cd web && cp .env.example .env && npm install && npm run dev
```
