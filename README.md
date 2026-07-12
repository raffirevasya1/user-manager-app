# User Manager App (Vue 3 + Tailwind + MockAPI)

## Setup

1. Install dependencies:
   ```
   npm install
   ```

2. Buat project di https://mockapi.io, tambahkan resource bernama `users`
   dengan field: `name` (string), `email` (string), `avatar` (string).

3. Buka `src/api.js`, ganti `<mockapi-url>` dengan URL project MockAPI kamu:
   ```js
   export const API_URL = 'https://<projectId>.mockapi.io/api/v1/users'
   ```

4. Jalankan dev server:
   ```
   npm run dev
   ```

## Fitur

- **Home (`/`)** — daftar semua user (avatar, nama, email), loading indicator,
  tombol edit & hapus per baris.
- **Tambah User (`/add`)** — form tambah user baru (POST ke MockAPI).
- **Edit User (`/edit/:id`)** — form edit user (GET data lalu PUT ke MockAPI).
- **Hapus User** — konfirmasi lalu DELETE ke MockAPI, list ter-update langsung
  tanpa reload.
- **Navigasi global** — navbar di `Layout.vue` (Home, Tambah User) yang
  dipakai di semua halaman via `<router-view>` + `<slot>`.
- **UI** — layout terpusat (`max-w-4xl mx-auto`), kartu putih dengan shadow,
  tabel dengan hover, form dengan lebar terbatas (`max-w-md`).

## Struktur Project

```
src/
  api.js               # URL MockAPI terpusat
  main.js
  App.vue
  router/index.js       # routing: '/', '/add', '/edit/:id'
  components/Layout.vue  # header + navbar + container
  views/
    UserList.vue
    AddUser.vue
    EditUser.vue
```

## Push ke GitLab/GitHub

```
git init
git add .
git commit -m "Initial commit - User Manager App"
git remote add origin <url-repo-kamu>
git branch -M main
git push -u origin main
```

Set repository visibility ke **Public** sebelum submit link tugas.
