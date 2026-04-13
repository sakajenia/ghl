# Project Setup Instructions

This repository currently does not have a shadcn/Tailwind/TypeScript project configured. Follow the steps below to set it up before using the components in `components/ui/` (e.g. `testimonial.tsx`, `shader-animation.tsx`).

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

## 6. Shader Animation component (`components/ui/shader-animation.tsx`)

This component renders an animated GLSL shader using [three.js](https://threejs.org/).
It is a client component (`"use client"`) and must be rendered on the client.

### Install the required dependency

```bash
npm install three
# optional: TypeScript types
npm install -D @types/three
```

### Default paths

After running `npx shadcn@latest init`, the relevant defaults from
`components.json` are:

- **UI components:** `@/components/ui` ← this component lives here
- **Styles:** `@/app/globals.css` (Next.js) or `@/src/index.css` (Vite)

The shader animation file has already been copied to
`components/ui/shader-animation.tsx`. The demo preview is in
`components/ui/shader-animation-demo.tsx`.

### Why `/components/ui` matters

See section **3. Why `components/ui` matters** above. In short:
- shadcn's `components.json` alias `"ui": "@/components/ui"` targets this
  exact folder, and the import `@/components/ui/shader-animation` in the demo
  will only resolve if the component is placed there.
- Keeping design-system primitives isolated from app-level code prevents
  accidental overwrite when re-running `shadcn add`.

If you have not run `shadcn init` yet, at a minimum make sure your
`tsconfig.json` has the `@/*` path alias pointing at the project root so that
`@/components/ui/shader-animation` resolves correctly:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

### Usage

```tsx
// app/page.tsx (Next.js) or any client-rendered page
import DemoOne from "@/components/ui/shader-animation-demo";

export default function Page() {
  return <DemoOne />;
}
```

Or use the primitive directly:

```tsx
import { ShaderAnimation } from "@/components/ui/shader-animation";

export default function Page() {
  return (
    <div className="relative flex h-[650px] w-full flex-col items-center justify-center overflow-hidden rounded-xl border bg-blue-700">
      <ShaderAnimation />
      <span className="absolute pointer-events-none z-10 text-center text-7xl leading-none font-semibold tracking-tighter whitespace-pre-wrap text-white">
        Shader Animation
      </span>
    </div>
  );
}
```

### Notes

- `ShaderAnimation` uses `w-full h-screen`, so wrap it in a sized container
  (like the demo does with `h-[650px]`) if you do not want it to fill the
  viewport.
- The component creates a `WebGLRenderer` and appends its canvas to the
  container ref on mount, and disposes of GPU resources on unmount.
- Because it touches `window` and WebGL, do not render it during SSR — in
  Next.js App Router the `"use client"` directive is sufficient; in the Pages
  Router, import it via `next/dynamic` with `{ ssr: false }`.
