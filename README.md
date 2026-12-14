<div align="center">

# Sall — Personal Portfolio

**Website portfolio modern untuk menampilkan profil, pengalaman, tech stack, dan proyek.**

[![Live Demo](https://img.shields.io/badge/Live-Demo-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://vsallzportfolio.my.id)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<a href="https://vsallzportfolio.my.id">
  <img src="public/images/hero.jpg" alt="Sall Portfolio" width="220" />
</a>

**[Kunjungi Website](https://vsallzportfolio.my.id)** · **[GitHub Profile](https://github.com/eqsvsall)**

</div>

## Tentang

Portfolio ini merupakan website pribadi milik **Sall**, seorang Fullstack Web Developer. Website dirancang responsif, cepat, dan memiliki nuansa interaktif melalui animasi, pemutar audio latar, chatbot, serta form kontak.

## Fitur

- Tampilan modern dengan mode ringan dan gelap
- Navigasi responsif untuk desktop dan mobile
- Animasi transisi dan micro-interactions
- Bagian profil, pengalaman, tech stack, dan proyek
- Showcase proyek dengan tautan demo dan repository
- Sal AI Assistant berbasis Groq
- Form kontak dengan pengiriman email melalui Gmail SMTP
- Optimasi metadata, sitemap, dan robots.txt

## Tech Stack

| Kategori | Teknologi |
| --- | --- |
| Framework | Next.js 16, React 19 |
| Bahasa | TypeScript |
| Styling | Tailwind CSS 4 |
| Animasi | Motion, React Intersection Observer |
| Backend | Next.js Route Handlers, Node.js |
| AI | Groq via OpenAI-compatible API |
| Email | Nodemailer |
| Markdown | React Markdown, Remark GFM |

## Struktur Proyek

```text
app/
├── api/
│   ├── chat/             # Endpoint chatbot Sal AI
│   └── send-email/       # Endpoint pengiriman email
├── about.tsx             # Tentang Sall
├── experience.tsx        # Pengalaman
├── project.tsx           # Showcase proyek
├── tech-stack.tsx        # Tech stack
└── page.tsx              # Halaman utama

components/
├── animations/           # Komponen animasi
├── Header.tsx
├── Footer.tsx
└── BackgroundAudio.tsx

public/
├── images/
├── music/
└── Sall_CV.pdf
```

## Menjalankan Secara Lokal

### Prasyarat

- Node.js 20 atau lebih baru
- npm

### Instalasi

```bash
git clone https://github.com/eqsvsall/eqsvsall.git
cd eqsvsall
npm install
```

### Environment Variables

Buat file `.env.local` di root proyek:

```env
# Chatbot Groq
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b

# Gmail SMTP
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_gmail_app_password
```

> Untuk Gmail, gunakan **App Password**, bukan password akun utama.

### Jalankan

```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000).

```bash
npm run build
npm run start
```

## Deployment

Proyek ini dapat diterapkan pada platform yang mendukung Next.js seperti Vercel. Pastikan seluruh environment variable tersedia pada pengaturan deployment.

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).

<div align="center">

Dibuat oleh **Sall**

[Instagram](https://instagram.com/eqsvsall) · [GitHub](https://github.com/vsalcoder)

</div>
