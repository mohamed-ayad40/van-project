<div align="center">

# 🚐 Van Project — React Router Practice

A van rental browsing app built while learning **React Router DOM** — nested routes, dynamic route params, loaders, and protected/layout routes.

[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)

</div>

---

## 📖 About

This project was built as a hands-on exercise while learning React Router DOM — specifically nested routing, dynamic segments (e.g. `/vans/:id`), route loaders, and layout routes with `<Outlet />`. It's based on Scrimba's "Vanlife" project structure, used here as a practical way to internalize routing patterns before applying them in production apps.

---

## ✨ What This Covers

- **Nested & Layout Routes** — Shared layouts with `<Outlet />` for host dashboard sections
- **Dynamic Route Params** — Van detail pages via `/vans/:id`
- **Route Loaders** — Data fetching tied directly to route definitions
- **Client-Side Filtering** — Filtering van listings by type via URL search params
- **Custom Express Server** — A small local API (`server.js`) serving van data for the app to consume

---

## 🛠️ Tech Stack

React · React Router DOM · Vite · Express (local mock API)

---

## 🚀 Getting Started

```bash
git clone https://github.com/mohamed-ayad40/van-project.git
cd van-project
npm install
npm start
```

> Note: Vite requires `.jsx` extensions for files containing JSX syntax.

---

## 📄 License

MIT © [Mohamed Ayad](https://github.com/mohamed-ayad40)
