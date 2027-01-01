# Starter Aplikasi CBT Online (Supabase + Cloudflare Pages)

## 1. Setup Supabase
1. Buat project baru di Supabase.
2. Buka **SQL Editor**, lalu jalankan seluruh isi file `supabase/schema.sql`.
3. Di menu **Authentication > Providers**, pastikan **Email** aktif.
4. Tambahkan minimal 1 user peserta dan (opsional) ubah role admin/guru di tabel `public.profiles`.
5. Tambahkan data ujian, soal, dan opsi jawaban di tabel `exams`, `questions`, `question_options`.

## 2. Jalankan di Lokal
```bash
npm install
cp .env.example .env
# Isi VITE_SUPABASE_URL dan VITE_SUPABASE_ANON_KEY di .env
npm run dev
```

## 3. Deploy Online ke Cloudflare Pages
1. Push folder ini ke repository GitHub / GitLab.
2. Buka Cloudflare Dashboard > **Workers & Pages** > **Create** > **Pages** > **Connect to Git**.
3. Pengaturan build:
   - Framework preset: `Vite`
   - Build command: `npm run build`
   - Output directory: `dist`
4. Tambahkan Environment Variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
5. Klik **Save and Deploy**. Aplikasi CBT Anda langsung online!
