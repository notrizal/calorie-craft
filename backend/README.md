# Calorie Craft - Backend Service

[![Backend CI & Test](https://github.com/notrizal/calorie-craft/actions/workflows/ci.yml/badge.svg)](https://github.com/notrizal/calorie-craft/actions/workflows/ci.yml)

Layanan REST API backend untuk aplikasi **Calorie Craft**, yang menyediakan endpoint untuk menghitung Body Mass Index (BMI), merekomendasikan resep makanan yang disesuaikan dengan kategori BMI menggunakan Spoonacular API, serta mengambil detail lengkap nutrisi dan instruksi resep.

🌐 **Production API:** [https://calorie-craft-backend.vercel.app/](https://calorie-craft-backend.vercel.app/)  
🔗 **Frontend:** [frontend/](../frontend) ([README Frontend](../frontend/README.md))  
🌐 **Frontend Live Demo:** [https://calorie-craft-frontend.netlify.app/](https://calorie-craft-frontend.netlify.app/)

---

## ✨ Fitur Utama

- **Kalkulator BMI (`POST /api/bmi/calculate`)**: Menghitung nilai BMI dari tinggi badan (`cm`) dan berat badan (`kg`), mengklasifikasikan kategori BMI, dan langsung mengembalikan hingga 100 rekomendasi resep yang relevan.
- **Rekomendasi Resep Berbasis Kategori BMI**: Menyesuaikan parameter pencarian ke [Spoonacular API](https://spoonacular.com/food-api) (*calories*, *protein*, *sugar*, dan pengurutan) sesuai kategori BMI pengguna.
- **Detail Resep (`GET /api/recipes/:id`)**: Mengambil informasi lengkap resep berdasarkan ID, termasuk daftar bahan, instruksi langkah demi langkah, fakta nutrisi, *Spoonacular Score*, dan *Health Score*.
- **Validasi Input Ketat**: Middleware validasi berbasis [Joi](https://joi.dev/) (`convert: false`, `abortEarly: false`) yang mengembalikan detail error per field dengan status `422`.
- **Konfigurasi CORS Terkontrol**: Membatasi akses ke origin frontend yang terdaftar (`http://localhost:5500`, `http://127.0.0.1:5500`, dan `https://calorie-craft-frontend.netlify.app`).
- **Unit & Integration Testing + CI**: Pengujian otomatis menggunakan Jest, Supertest, dan Nock pada `controllers`, `services`, `routes`, dan `middleware`, serta terintegrasi dengan GitHub Actions ([ci.yml](../.github/workflows/ci.yml)).

---

## 🛠️ Teknologi yang Digunakan

- **Runtime & Framework**: Node.js (v18.x+), Express `^5.1.0` (CommonJS)
- **Validasi & HTTP Client**: Joi `^17.13.3`, Axios `^1.9.0`
- **Konfigurasi & Keamanan**: `dotenv` `^16.5.0`, `cors` `^2.8.5`
- **Testing**: Jest `^29.7.0`, Supertest `^7.1.1`, Nock `^14.0.5`
- **CI/CD & Package Manager**: GitHub Actions, [pnpm](https://pnpm.io/)

---

## 📁 Struktur Direktori

```text
backend/
├── controllers/
│   ├── bmiController.js           # Handler perhitungan BMI + pengambilan resep
│   └── recipeController.js        # Handler detail resep berdasarkan ID
├── middleware/
│   ├── validation.js              # Middleware validasi Joi generik
│   └── validationSchema.js        # Skema validasi input BMI (height, weight, gender)
├── routes/
│   ├── bmiRoutes.js               # Routing /api/bmi
│   └── recipeRoutes.js            # Routing /api/recipes
├── services/
│   ├── bmiService.js              # Kalkulasi nilai & klasifikasi kategori BMI
│   └── recipeService.js           # Integrasi Spoonacular API (complexSearch & information)
├── test/                          # Unit & integration tests (controllers, services, routes, middleware)
├── utils/
│   └── validation.js              # Fungsi helper validasi tinggi & berat badan
├── app.js                         # Konfigurasi Express, CORS, dan routing
├── index.js                       # Entry point server HTTP
├── jest.config.cjs                # Konfigurasi Jest
└── package.json                   # Script & daftar dependensi
```

---

## 📊 Aturan Kategori BMI & Parameter Resep

Perhitungan BMI menggunakan rumus:

$$\text{BMI} = \frac{\text{weight (kg)}}{\left(\frac{\text{height (cm)}}{100}\right)^2}$$

Berdasarkan hasil BMI, `recipeService.js` memetakan kriteria pencarian ke Spoonacular `/recipes/complexSearch` (`number=100`, `addRecipeInformation=true`, `addRecipeNutrition=true`) sebagai berikut:

| Kategori BMI | Rentang BMI | Kriteria Resep Spoonacular | Urutan (`sort`) |
| :--- | :--- | :--- | :--- |
| `Underweight` | `< 18.5` | `minCalories: 600`, `minProtein: 25` | `calories` (`desc`) |
| `Normal weight` | `18.5` hingga `< 24.9` | `minCalories: 400`, `maxCalories: 700` | `healthiness` (`desc`) |
| `Overweight` | `24.9` hingga `< 29.9` | `maxCalories: 500`, `minProtein: 20` | `calories` (`asc`) |
| `Obesity` | `>= 29.9` | `maxCalories: 400`, `minProtein: 25`, `maxSugar: 10` | `calories` (`asc`) |

---

## 🚀 Instalasi dan Menjalankan Proyek

### Prasyarat

- [Node.js](https://nodejs.org/) (v18.x atau lebih tinggi)
- [pnpm](https://pnpm.io/)
- API Key dari [Spoonacular API](https://spoonacular.com/food-api)

### Langkah-langkah

1. **Clone repositori monorepo dan masuk ke folder `backend/`:**

   ```bash
   git clone https://github.com/notrizal/calorie-craft.git
   cd calorie-craft/backend
   ```

2. **Instal dependensi:**

   ```bash
   pnpm install
   ```

3. **Siapkan Environment Variables:**

   Buat file `.env` di direktori root proyek:

   ```env
   SPOONACULAR_API_KEY=your_spoonacular_api_key_here
   PORT=3000
   ```

   - `SPOONACULAR_API_KEY` *(wajib)*: API key untuk mengakses endpoint Spoonacular.
   - `PORT` *(opsional)*: Port HTTP server (default: `3000`).

4. **Menjalankan Server:**

   ```bash
   pnpm start
   ```

   Server akan berjalan di `http://localhost:3000` (atau sesuai nilai `PORT` di `.env`).

   > **Catatan:** Script `pnpm dev` menjalankan `nodemon index.js`. Pastikan `nodemon` sudah terinstal secara global jika ingin menggunakan mode watch tersebut.

---

## 🧪 Menjalankan Tes & CI

Suite pengujian menggunakan **Jest**, **Supertest**, dan **Nock** (HTTP request ke Spoonacular di-mock sehingga dapat dijalankan tanpa kuota API eksternal).

- **Menjalankan seluruh unit & integration test:**

  ```bash
  pnpm test
  ```

- **Menjalankan tes beserta laporan coverage:**

  ```bash
  pnpm run test:coverage
  ```

  Laporan HTML interaktif akan dibuat di `coverage/lcov-report/index.html`.

Workflow GitHub Actions pada [ci.yml](../.github/workflows/ci.yml) berjalan otomatis pada setiap `push` dan `pull_request` ke branch `main`, `master`, atau `develop` (ketika ada perubahan pada `backend/**` atau file workflow) menggunakan Node.js `18.x` dan `pnpm` v9 untuk menjalankan `pnpm test` dan `pnpm run test:coverage`.

---

## 📡 Dokumentasi API Endpoints

### 1. Hitung BMI & Dapatkan Rekomendasi Resep

- **Endpoint:** `POST /api/bmi/calculate`
- **Validasi Request Body (`application/json`):**
  - `height` *(number, wajib)*: Tinggi badan dalam cm, nilai positif, maksimal 2 angka desimal.
  - `weight` *(number, wajib)*: Berat badan dalam kg, nilai positif, maksimal 2 angka desimal.
  - `gender` *(string, wajib)*: `"male"` atau `"female"`.

**Contoh Request:**

```bash
curl -X POST http://localhost:3000/api/bmi/calculate \
  -H "Content-Type: application/json" \
  -d '{"height": 175, "weight": 70, "gender": "male"}'
```

**Contoh Response `200 OK`:**

```json
{
  "bmi": "22.86",
  "category": "Normal weight",
  "recipes": [
    {
      "id": 716429,
      "title": "Pasta with Garlic, Scallions, Cauliflower & Breadcrumbs",
      "image": "https://img.spoonacular.com/recipes/716429-312x231.jpg",
      "calories": "584 kcal",
      "readyInMinutes": 45
    }
  ]
}
```

**Contoh Response `422 Unprocessable Entity` (Input Tidak Valid):**

```json
{
  "status": "error",
  "message": "Input not valid",
  "errors": [
    {
      "field": "height",
      "message": "Height must be a positive value."
    },
    {
      "field": "gender",
      "message": "Gender must be either male or female."
    }
  ]
}
```

---

### 2. Ambil Detail Resep

- **Endpoint:** `GET /api/recipes/:id`
- **Path Parameter:**
  - `id` *(string/number, wajib)*: ID resep dari Spoonacular.

**Contoh Request:**

```bash
curl http://localhost:3000/api/recipes/716429
```

**Contoh Response `200 OK`:**

```json
{
  "id": 716429,
  "title": "Pasta with Garlic, Scallions, Cauliflower & Breadcrumbs",
  "image": "https://img.spoonacular.com/recipes/716429-556x370.jpg",
  "ingredients": [
    "1 lb pasta",
    "3 tbsp olive oil"
  ],
  "instructions": "...",
  "analyzedInstructions": [
    {
      "name": "",
      "steps": [
        {
          "number": 1,
          "step": "Cook the pasta according to package directions."
        }
      ]
    }
  ],
  "nutrition": [
    {
      "name": "Calories",
      "amount": 584.46,
      "unit": "kcal"
    }
  ],
  "sourceUrl": "https://fullbellysisters.blogspot.com/...",
  "spoonacularScore": 83.5,
  "healthScore": 19,
  "readyInMinutes": 45,
  "servings": 2
}
```

**Contoh Response `500 Internal Server Error`:**

```json
{
  "message": "Tidak bisa mengambil detail resep."
}
```
