# Calorie Craft

[![Backend CI & Test](https://github.com/notrizal/calorie-craft/actions/workflows/ci.yml/badge.svg)](https://github.com/notrizal/calorie-craft/actions/workflows/ci.yml)

**Calorie Craft** adalah aplikasi web rekomendasi makanan berbasis Body Mass Index (BMI) yang membantu pengguna menghitung BMI serta menemukan resep makanan dan informasi nutrisi yang sesuai dengan kategori tubuh mereka.

👉 **Frontend Live Demo:** [https://calorie-craft-frontend.netlify.app/](https://calorie-craft-frontend.netlify.app/)  
🚀 **Backend Production API:** [https://calorie-craft-backend.vercel.app/](https://calorie-craft-backend.vercel.app/)

---

## 🏗️ Arsitektur Monorepo

Repository ini menggabungkan aplikasi frontend dan layanan backend REST API dalam satu monorepo:

```text
calorie-craft/
├── .github/workflows/ci.yml   # GitHub Actions CI untuk pengujian otomatis backend
├── frontend/                  # Aplikasi web statis (HTML, Vanilla JS, Tailwind CSS v3)
├── backend/                   # REST API (Node.js, Express, Joi, Spoonacular API)
└── README.md                  # Dokumentasi utama monorepo
```

| Direktori | Peran | Stack Utama | Dokumentasi |
| :--- | :--- | :--- | :--- |
| `frontend/` | Antarmuka kalkulator BMI, eksplorasi resep, filter kategori, pencarian, pagination, dan detail nutrisi | HTML5, Vanilla JS, Tailwind CSS v3 | [frontend/README.md](./frontend/README.md) |
| `backend/` | Kalkulasi BMI, pemetaan kategori ke parameter Spoonacular API, validasi input, dan unit/integration test | Node.js, Express 5, Joi, Axios, Jest | [backend/README.md](./backend/README.md) |

---

## 🔄 Alur Kerja Aplikasi

1. Pengguna memasukkan tinggi badan (`cm`), berat badan (`kg`), dan jenis kelamin pada halaman kalkulator (`frontend/dist/index.html`).
2. Frontend mengirim permintaan `POST /api/bmi/calculate` ke backend.
3. Backend memvalidasi input menggunakan Joi, menghitung nilai dan kategori BMI (`Underweight`, `Normal weight`, `Overweight`, atau `Obesity`), lalu mengambil hingga 100 resep dari Spoonacular API sesuai kriteria nutrisi kategori tersebut.
4. Frontend menyimpan hasil di `localStorage` dan menampilkan daftar resep dengan filter kategori, pencarian, dan pagination (`frontend/dist/recipes.html`).
5. Saat resep dipilih, halaman detail (`frontend/dist/detail-recipes.html`) mengambil detail bahan, nutrisi, dan instruksi melalui `GET /api/recipes/:id` dan menyimpannya ke cache `localStorage`.

---

## 🚀 Menjalankan Secara Lokal

### Prasyarat

- [Node.js](https://nodejs.org/) (v18.x atau lebih tinggi)
- [pnpm](https://pnpm.io/)
- API Key dari [Spoonacular API](https://spoonacular.com/food-api)

### 1. Clone Repository

```bash
git clone https://github.com/notrizal/calorie-craft.git
cd calorie-craft
```

### 2. Jalankan Backend (`backend/`)

```bash
cd backend
pnpm install
```

Buat file `backend/.env`:

```env
SPOONACULAR_API_KEY=your_spoonacular_api_key_here
PORT=3000
```

Jalankan server backend:

```bash
pnpm start
```

Server backend akan berjalan di `http://localhost:3000`.

### 3. Jalankan Frontend (`frontend/`)

Buka terminal baru dari root repository:

```bash
cd frontend
pnpm install
pnpm dev
```

Pada terminal terpisah (atau menggunakan VS Code Live Server), sajikan folder `frontend/dist` di port `5500` agar sesuai dengan konfigurasi CORS backend:

```bash
npx serve frontend/dist -l 5500
```

Buka `http://localhost:5500` di browser.

> **Catatan:** Secara default, URL fetch API di `frontend/dist/js/indexScript.js` dan `frontend/dist/js/detail-recipesScript.js` mengarah ke backend yang di-deploy di Vercel. Jika ingin menguji terhadap backend lokal, ubah base URL tersebut ke `http://localhost:3000`.

---

## 🧪 Testing & Continuous Integration

Pengujian backend dijalankan menggunakan **Jest**, **Supertest**, dan **Nock**:

```bash
cd backend
pnpm test
pnpm run test:coverage
```

Workflow GitHub Actions pada [ci.yml](./.github/workflows/ci.yml) berjalan otomatis pada `push` dan `pull_request` ke branch `main`, `master`, atau `develop` ketika ada perubahan pada `backend/**` atau file workflow itu sendiri.

---

## ☁️ Catatan Konfigurasi Hosting

- **Netlify (Frontend):** Set *Base directory* ke `frontend`, *Build command* ke `pnpm build`, dan *Publish directory* ke `dist`.
- **Vercel (Backend):** Set *Root Directory* project ke `backend`.

---

## 👥 Tim Pengembang

- **Rizal Ramadhan**: Ketua | Backend
- **Rainer Fabian Siregar**: Anggota | Frontend
- **Reva Dliya Afifah**: Anggota | Proposal
- **Ryan Mahesa**: Anggota | Design
- **Fikri Lazuar**: Anggota | Report
