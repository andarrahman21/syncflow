# SyncFlow Landing Page

Platform Quality Digital untuk Manufaktur Indonesia.

## Deploy ke Vercel

### Cara 1: Via Vercel CLI (Tercepat)

```bash
# Install Vercel CLI
npm i -g vercel

# Login
vercel login

# Deploy (dari folder syncflow-site)
cd syncflow-site
vercel

# Deploy ke production
vercel --prod
```

### Cara 2: Via GitHub + Vercel Dashboard

1. Buat repository baru di GitHub
2. Push folder ini ke repository:
   ```bash
   cd syncflow-site
   git init
   git add .
   git commit -m "Initial commit - SyncFlow landing page"
   git remote add origin https://github.com/USERNAME/syncflow-landing.git
   git push -u origin main
   ```
3. Buka [vercel.com](https://vercel.com), login
4. Klik "Add New Project"
5. Import repository GitHub
6. Settings otomatis terdeteksi dari `vercel.json`
7. Klik "Deploy"

### Cara 3: Via Vercel Dashboard (Drag & Drop)

1. Buka [vercel.com/new](https://vercel.com/new)
2. Pilih "Upload" di bagian bawah
3. Drag & drop folder `syncflow-site`
4. Klik Deploy

## Custom Domain

Setelah deploy, untuk menghubungkan domain `syncflow.id`:

1. Di Vercel Dashboard → Project → Settings → Domains
2. Tambahkan `syncflow.id`
3. Update DNS records di registrar domain:
   - Type: `A`, Name: `@`, Value: `76.76.21.21`
   - Type: `CNAME`, Name: `www`, Value: `cname.vercel-dns.com`

## Struktur File

```
syncflow-site/
├── public/
│   ├── index.html      # Landing page utama
│   ├── logo.png        # Logo SyncFlow
│   ├── sitemap.xml     # Sitemap untuk SEO
│   └── robots.txt      # Robots configuration
├── vercel.json         # Vercel deployment config
├── package.json        # Project metadata
└── README.md           # File ini
```

## Setelah Deploy

- [ ] Update domain di `sitemap.xml` jika bukan `syncflow.id`
- [ ] Setup Google Search Console dan submit sitemap
- [ ] Test semua link dan form
- [ ] Cek mobile responsiveness
