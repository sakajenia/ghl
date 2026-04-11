# Project Setup Instructions

This repository currently does not have a shadcn/Tailwind/TypeScript project configured. Follow the steps below to set it up before using the `components/ui/testimonial.tsx` component.

## 1. Create a new project (Next.js example)

```bash
npx create-next-app@latest my-app --typescript --tailwind --eslint
cd my-app
```

This bootstraps a project that already includes **TypeScript** and **Tailwind CSS**.

If you prefer Vite:

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

Then configure `tailwind.config.js` content paths and add the Tailwind directives to your CSS entry file:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## 2. Initialize shadcn/ui

```bash
npx shadcn@latest init
```

The CLI will ask a few questions. Accept the defaults, or customize. Typical answers:

- Style: `Default`
- Base color: `Slate`
- CSS variables: `Yes`

This generates `components.json` with aliases. The default paths are:

- **Components:** `@/components`
- **UI components:** `@/components/ui`
- **Utils:** `@/lib/utils`
- **Styles:** `@/app/globals.css` (Next.js) or `@/src/index.css` (Vite)

## 3. Why `components/ui` matters

The shadcn CLI, by convention, writes every generated primitive to `components/ui`. Keeping this folder is important because:

1. **Path alias compatibility** — the generated `components.json` sets `"ui": "@/components/ui"`. Any `shadcn add` command will write to this location and imports like `@/components/ui/button` depend on it.
2. **Separation of concerns** — `components/ui` holds low-level, reusable design primitives, while the parent `components/` folder holds app-specific composite components. This keeps the design system isolated.
3. **Upgrade safety** — running `shadcn add` again to update a primitive will overwrite files in `components/ui`, so keeping app-level code out of that folder prevents accidental loss.

If your project uses a different path, update `components.json` accordingly, but it is strongly recommended to keep `components/ui`.

## 4. Required dependency for the testimonial component

The component imports `cn` from `@/lib/utils`, which is created by `shadcn init`. If it is not present, create it manually:

```ts
// lib/utils.ts
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

Install the required packages:

```bash
npm install clsx tailwind-merge
```

## 5. Use the component

```tsx
import Testimonial from "@/components/ui/testimonial";

export default function Page() {
  return <Testimonial />;
}
```
