# UserHub App — Vue 3 Layouting + API

Praktikum Pertemuan 13 & 14 — Web Programming IF-4A

## Deskripsi
Aplikasi Vue 3 yang menerapkan konsep layouting (Header, Sidebar, Main Content) dan integrasi REST API menggunakan [reqres.in](https://reqres.in).

## Fitur
- ✅ Layout responsif (Header + Sidebar + Konten) dengan Tailwind CSS
- ✅ Vue Router untuk navigasi SPA
- ✅ **GET** Daftar pengguna dari `https://reqres.in/api/users`
- ✅ **GET** Detail pengguna dari `https://reqres.in/api/users/:id`
- ✅ **POST** Tambah pengguna baru ke `https://reqres.in/api/users`
- ✅ Composition API (`script setup`, `ref`, `onMounted`)
- ✅ Loading state & error handling

## Teknologi
- Vue 3 + Vite
- Vue Router 4
- Tailwind CSS 3
- Axios

## Cara Menjalankan

```bash
npm install
npm run dev
```

## Struktur Project

```
src/
├── components/
│   ├── Header.vue
│   ├── Sidebar.vue
│   └── Layout.vue
├── views/
│   ├── Home.vue
│   ├── UserList.vue
│   ├── UserDetail.vue
│   ├── CreateUser.vue
│   └── About.vue
├── router/
│   └── index.js
├── App.vue
└── main.js
```

## Info Mahasiswa
- **Nama:** Abdul Ginanjar
- **NIM:** D112411091
- **Kelas:** IF-4A
