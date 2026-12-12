# ResponsiGuard — setup (±15 menit)

1. **Supabase** (gratis): buat project → SQL Editor → jalankan `schema.sql`.
2. Storage → buat bucket **soal** (Private) → upload PDF dengan nama persis `soal.pdf` (maks ±4 MB).
3. Table Editor → tabel `peserta` → Import CSV dengan kolom `nim,nama,kode` (190 baris; `kode` unik/acak per peserta).
4. **Vercel**: deploy folder ini (GitHub atau `vercel` CLI). Isi Environment Variables:
   - `SUPABASE_URL` (Project Settings → API)
   - `SUPABASE_SERVICE_KEY` (service_role key, rahasia)
   - `SESSION_SECRET` (string acak panjang)
   - `ADMIN_PASSWORD` (password dosen)
   - `MAX_PELANGGARAN` (opsional, default 3)
5. Peserta buka `/`, dosen/pengawas buka `/admin.html` (pantau & buka/kunci per peserta, auto-refresh 10 detik).
