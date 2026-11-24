# 06-notehub-nextjs

NoteHub на Next.js (App Router): головна сторінка, список нотаток з пошуком, пагінацією та створенням нотатки, сторінка деталей нотатки. Дані завантажуються на сервері (SSR + prefetch через TanStack Query) і гідратуються на клієнті.

Стек: Next.js, TypeScript, TanStack Query, axios, Formik + Yup, React Paginate, use-debounce, CSS Modules.

## Запуск

1. `npm install`
2. Створіть файл `.env` з рядком `NEXT_PUBLIC_NOTEHUB_TOKEN=ваш_токен`
3. `npm run dev`
