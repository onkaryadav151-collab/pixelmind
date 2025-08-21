# 🛍️ PixelMind E-commerce Frontend Assignment

This is a responsive e-commerce product listing page built using modern React tools as part of the PixelMind frontend developer assignment.

Live Demo 👉 [View Project on Vercel](https://your-vercel-link.vercel.app)

---

## 🚀 Tech Stack

- ⚛️ [Next.js 13+](https://nextjs.org/)
- 💨 [Tailwind CSS](https://tailwindcss.com/)
- 🧠 [Zustand](https://github.com/pmndrs/zustand)
- 📦 [React Query](https://tanstack.com/query)
- 🧾 [React Hook Form](https://react-hook-form.com/)
- ✅ [Zod](https://zod.dev/)

---

## 📸 Features

- Add products using a form with validation (React Hook Form + Zod)
- Product list filterable by category and searchable by title
- Local state management using Zustand
- Product modal to show detailed info
- LocalStorage support (products persist on refresh)
- Fully responsive and styled using Tailwind CSS

---

## 📂 Project Structure

pixelmind-ecommerce/
├── app/
│ ├── layout.tsx
│ ├── page.tsx
│ └── globals.css
├── components/
│ ├── AddProductForm.tsx
│ ├── CategoryFilter.tsx
│ ├── ProductModal.tsx
│ └── SearchBar.tsx
├── hooks/
│ ├── useProductsList.ts
│ └── useProduct.ts
├── store/
│ └── useStore.ts
├── utils/
│ └── storage.ts
├── public/
│ └── favicon.ico
├── README.md
├── tailwind.config.js
├── postcss.config.js
└── tsconfig.json
