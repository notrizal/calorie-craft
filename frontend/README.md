# Calorie Craft - Frontend

Aplikasi web frontend untuk **Calorie Craft**, platform rekomendasi makanan berbasis Body Mass Index (BMI) yang membantu pengguna menghitung BMI dan menemukan resep makanan lengkap dengan informasi nutrisi sesuai kategori tubuh mereka.

👉 **Live Demo:** [https://calorie-craft-frontend.netlify.app/](https://calorie-craft-frontend.netlify.app/)  
🔗 **Backend Repository:** [notrizal/calorie-craft-backend](https://github.com/notrizal/calorie-craft-backend)

---

## ✨ Fitur Utama

- **Kalkulator BMI (`dist/index.html`)**:
  - Menghitung BMI berdasarkan input tinggi badan (`cm`), berat badan (`kg`), dan jenis kelamin (`Male` / `Female`).
  - Menampilkan pesan validasi per field sesuai respons error dari backend.
  - Menyimpan hasil BMI dan daftar rekomendasi resep di `localStorage` (`bmiData`) serta menampilkan overlay loading saat memproses permintaan.
- **Eksplorasi & Filter Resep (`dist/recipes.html`)**:
  - Menampilkan badge status kategori BMI (`Underweight`, `Normal weight`, `Overweight`, `Obesity`) dengan indikator warna berbeda.
  - Kategorisasi resep otomatis di sisi klien berdasarkan judul resep (seperti *Pasta Dishes*, *Pizza*, *Soups & Stews*, *Salads*, *Sandwiches & Burgers*, *Seafood & Fish*, *Chicken Dishes*, *Beef & Red Meat*, *Vegetarian & Plant-Based*, *Desserts*, *Appetizers & Snacks*, *Breakfast*, dan *Other Delicious Dishes*).
  - Pencarian judul resep secara *real-time* dan pagination (20 resep per halaman).
- **Detail Resep Lengkap (`dist/detail-recipes.html`)**:
  - Menampilkan gambar, daftar bahan (*ingredients*), fakta nutrisi utama (*Calories*, *Protein*, *Carbohydrates*, *Fat*, *Fiber*, *Sugar*), dan langkah memasak (*instructions*).
  - Menampilkan *Spoonacular Score* dan *Health Score*.
  - Fitur **Share** untuk menyalin tautan detail resep ke clipboard.
  - Caching detail resep di `localStorage` (`recipe_<id>`) untuk mempercepat pemuatan ulang.
- **Navigasi Responsif & About Us (`dist/about.html`)**:
  - Header responsif dengan menu drawer pada tampilan mobile (`dist/js/headerScript.js`).
  - Tombol **Calculate ->** untuk menghapus cache BMI dan menghitung ulang BMI dari awal.
  - Halaman informasi aplikasi, visi & misi, daftar tim pengembang, dan tech stack.

---

## 🛠️ Teknologi yang Digunakan

- **Markup & Scripting**: HTML5, Vanilla JavaScript (`fetch` API, `localStorage`)
- **Styling**: [Tailwind CSS v3](https://tailwindcss.com/), PostCSS, Autoprefixer
- **Typography & Icons**: Google Fonts (`Inter`), Font Awesome 6.7.2 (CDN pada halaman detail resep)
- **Package Manager**: [pnpm](https://pnpm.io/)
- **Deployment**: Netlify (menyajikan direktori `dist/`)

---

## 📁 Struktur Direktori

```text
calorie-craft-frontend/
├── dist/                          # File statis siap deploy (public root)
│   ├── assets/images/             # Aset gambar halaman kalkulator
│   ├── css/style.css              # Output CSS hasil build Tailwind
│   ├── js/
│   │   ├── headerScript.js        # Logika menu mobile & tombol hitung ulang BMI
│   │   ├── indexScript.js         # Logika form kalkulator BMI & request ke backend
│   │   ├── recipesScript.js       # Filter kategori, pencarian, & pagination resep
│   │   └── detail-recipesScript.js# Pengambilan, caching, & render detail resep
│   ├── index.html                 # Halaman utama (Kalkulator BMI)
│   ├── recipes.html               # Halaman daftar rekomendasi resep
│   ├── detail-recipes.html        # Halaman detail resep & nutrisi
│   └── about.html                 # Halaman profil aplikasi & tim
├── playground/                    # File HTML prototipe / eksperimen UI
├── src/css/input.css              # Entry point Tailwind CSS
├── tailwind.config.js             # Konfigurasi Tailwind CSS
└── package.json                   # Konfigurasi script & dependensi dev
```

---

## 🚀 Instalasi dan Menjalankan Secara Lokal

### Prasyarat

- [Node.js](https://nodejs.org/) (v18.x atau lebih tinggi)
- [pnpm](https://pnpm.io/)

### Langkah-langkah

1. **Clone repositori ini:**

   ```bash
   git clone https://github.com/notrizal/calorie-craft-frontend.git
   cd calorie-craft-frontend
   ```

2. **Instal dependensi:**

   ```bash
   pnpm install
   ```

3. **Build atau jalankan Tailwind CSS watch mode:**

   - Mode development (auto-rebuild CSS saat file berubah):

     ```bash
     pnpm dev
     ```

   - Mode produksi (minify CSS):

     ```bash
     pnpm build
     ```

4. **Jalankan aplikasi statis dari folder `dist/`:**

   Anda dapat menggunakan **VS Code Live Server** pada `dist/index.html` atau menjalankan static server di port `5500` agar sesuai dengan konfigurasi CORS backend:

   ```bash
   npx serve dist -l 5500
   ```

   Lalu buka `http://localhost:5500` (atau `http://127.0.0.1:5500`) di browser.

> **Catatan Konfigurasi Backend:**  
> Saat ini endpoint API pada `dist/js/indexScript.js` dan `dist/js/detail-recipesScript.js` mengarah ke layanan backend yang di-deploy di Vercel (`https://calorie-craft-backend-bjqrbfftv-rizal2214s-projects.vercel.app`). Jika ingin menghubungkannya ke instance backend lokal, ubah base URL `fetch` pada kedua file tersebut ke `http://localhost:3000`.

---

## 📜 Script Tersedia

| Script | Perintah | Deskripsi |
| :--- | :--- | :--- |
| `dev` | `pnpm dev` | Menjalankan Tailwind CLI dalam mode `--watch` (`src/css/input.css` → `dist/css/style.css`). |
| `build` | `pnpm build` | Mem-build dan me-minify CSS produksi ke `dist/css/style.css`. |

---

## 👥 Tim Pengembang

- **Rizal Ramadhan**: Ketua | Backend
- **Rainer Fabian Siregar**: Anggota | Frontend
- **Reva Dliya Afifah**: Anggota | Proposal
- **Ryan Mahesa**: Anggota | Design
- **Fikri Lazuar**: Anggota | Report
