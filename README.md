# React + TypeScript + Tailwind v4 Starter

A minimal boilerplate to kickstart projects with **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Vite** — plus **ESLint**, **Prettier**, and **path aliases**.

## ✅ Prerequisites
- **Node.js**: 20.19+ or 22.12+ (Vite requires a modern Node version)
- **npm** (or yarn/pnpm/bun)

## 🚀 Quick Start
If you downloaded the ZIP:
```bash
cd react-ts-tailwind-starter
npm install
npm run dev
```

If you cloned a repo:
```bash
git clone https://github.com/your-username/react-ts-tailwind-starter.git
cd react-ts-tailwind-starter
npm install
npm run dev
```

## 🧱 What’s Inside
- ⚡ **Vite** for fast dev + HMR
- 🎨 **Tailwind CSS v4** via the official Vite plugin (`@tailwindcss/vite`)
- 🟦 **TypeScript** (strict)
- 🧹 **ESLint** + **Prettier** preconfigured
- 🗂 **Path aliases** (`@/*`) via `tsconfig.json` + `vite.config.ts`

## 📂 Folder Structure
```
react-ts-tailwind-starter
├── src/
│   ├── components/       # Reusable UI components
│   ├── pages/            # Page-level components
│   ├── hooks/            # Custom React hooks
│   ├── utils/            # Utility functions
│   ├── App.tsx           # Root app component
│   ├── main.tsx          # Entry point
│   └── index.css         # Tailwind import (@import "tailwindcss")
├── .eslintrc.cjs
├── .prettierrc
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## 🛠 Scripts
| Command            | Description                         |
|--------------------|-------------------------------------|
| `npm run dev`      | Start the dev server                |
| `npm run build`    | Build for production                |
| `npm run preview`  | Preview the production build        |
| `npm run lint`     | Run ESLint                          |

## 🎨 Tailwind Usage
Tailwind v4 is enabled via the Vite plugin. Styles are loaded from `src/index.css`:
```css
@import "tailwindcss";
```
Use utility classes directly in your components:
```tsx
export default function App() {
  return (
    <div className="min-h-screen grid place-items-center bg-gray-100">
      <h1 className="text-4xl font-bold text-blue-600">
        Hello Tailwind + React + TS 🚀
      </h1>
    </div>
  )
}
```

## 🧩 Path Aliases
We map `@/*` to `src/*`. Example:
```ts
import MyComponent from '@/components/MyComponent'
```

## ❗ Troubleshooting
- **`vite` not found / build fails** → Ensure Node 20.19+ or 22.12+.
- **Tailwind classes not applied** → Confirm `@tailwindcss/vite` is in `vite.config.ts` and `@import "tailwindcss";` exists in `src/index.css`.
- **TypeScript path alias not working** → Check the `paths` in `tsconfig.json` and the `alias` in `vite.config.ts`.

Happy hacking! ✨
