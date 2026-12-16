# Visor — shell, config, app and CSS source

Verbatim source for the project shell. Open when building Visor, or when changing the title, fonts, pinned versions, entry point, page composition, global CSS or shared types. Write each file out unchanged at the path in its heading.

## File: `index.html`


```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Visor - Advanced VR Innovation</title>
    <meta name="description" content="Discover advanced VR innovation with Visor. Empowering businesses with next-generation VR technology." />
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@800;900&family=Outfit:wght@600;700;800;900&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Syne:wght@700;800&display=swap" rel="stylesheet">
  </head>
  <body class="bg-slate-900 text-slate-900 antialiased overflow-x-hidden selection:bg-cyan-500 selection:text-white">
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

## File: `package.json`


```json
{
  "name": "visor",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "tsc --noEmit"
  },
  "dependencies": {
    "lucide-react": "^0.546.0",
    "motion": "^12.23.24",
    "react": "^19.0.1",
    "react-dom": "^19.0.1"
  },
  "devDependencies": {
    "@tailwindcss/vite": "^4.1.14",
    "@types/node": "^22.14.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "@vitejs/plugin-react": "^5.0.4",
    "tailwindcss": "^4.1.14",
    "typescript": "~5.8.2",
    "vite": "^6.2.3"
  }
}
```

## File: `tsconfig.json`


```json
{
  "compilerOptions": {
    "target": "ES2022",
    "experimentalDecorators": true,
    "useDefineForClassFields": false,
    "module": "ESNext",
    "lib": [
      "ES2022",
      "DOM",
      "DOM.Iterable"
    ],
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "moduleDetection": "force",
    "allowJs": true,
    "jsx": "react-jsx",
    "allowImportingTsExtensions": true,
    "noEmit": true
  }
}
```

## File: `vite.config.ts`


```ts
import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';
import {defineConfig} from 'vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

## File: `.gitignore`


```
node_modules
dist
.DS_Store
```

## File: `src/main.tsx`


```tsx
import {StrictMode} from 'react';
import {createRoot} from 'react-dom/client';
import App from './App.tsx';
import './index.css';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

## File: `src/App.tsx`


```tsx
import React, { useState } from 'react';
import { Navbar } from './components/Navbar';
import { CinematicHeroVideo } from './components/CinematicHeroVideo';
import { HeroCardsBanner } from './components/HeroCardsBanner';
import { InteractiveModals } from './components/InteractiveModals';

const VIDEO_BG_URL =
  '/hero.mp4';

export default function App() {
  const [activeNav, setActiveNav] = useState('Explore');
  const [activeModal, setActiveModal] = useState<
    'buy' | 'get-started' | 'learn-more' | 'reviews' | null
  >(null);

  return (
    <div className="min-h-screen bg-[#eaf1f7] flex flex-col items-center justify-start selection:bg-cyan-500 selection:text-white pb-16">
      
      {/* ============================================================ */}
      {/* HEADER SECTION (NAVBAR AT TOP, VIDEO CLEANLY BELOW) */}
      {/* ============================================================ */}
      <header className="w-full max-w-[1440px] px-3 sm:px-6 lg:px-8 pt-3 sm:pt-4 flex flex-col gap-3 sm:gap-4">
        {/* Navigation Bar at Top - Dedicated space, no overlap with video */}
        <Navbar
          activeNav={activeNav}
          onNavClick={(nav) => setActiveNav(nav)}
          onGetStartedClick={() => setActiveModal('get-started')}
        />

        {/* 16:9 Aspect Ratio Cinematic Video Frame */}
        <div
          id="header-16-9-frame"
          className="relative w-full aspect-[16/9] min-h-[380px] sm:min-h-[460px] md:min-h-[520px] lg:min-h-[580px] max-h-[720px] rounded-2xl sm:rounded-3xl overflow-hidden shadow-2xl bg-black"
        >
          {/* 
            Layer 1: Background Video (100% Opacity)
            Layer 2: Oversized "FUTURE VISION" Typography flanking the character
          */}
          <CinematicHeroVideo videoUrl={VIDEO_BG_URL} />
        </div>
      </header>

      {/* ============================================================ */}
      {/* 3 HORIZONTAL ANGLED BOXES EXACTLY BELOW THE VIDEO (Image 2) */}
      {/* ============================================================ */}
      <section className="w-full">
        <HeroCardsBanner
          onBuyNowClick={() => setActiveModal('buy')}
          onLearnMoreClick={() => setActiveModal('learn-more')}
          onReviewsClick={() => setActiveModal('reviews')}
        />
      </section>

      {/* Interactive Feature Modals */}
      <InteractiveModals
        activeModal={activeModal}
        onClose={() => setActiveModal(null)}
      />
    </div>
  );
}
```

## File: `src/index.css`


```css
@import "tailwindcss";

@layer base {
  body {
    font-family: 'Plus Jakarta Sans', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  }
  
  h1, h2, h3, h4, h5, h6 {
    font-family: 'Outfit', 'Plus Jakarta Sans', sans-serif;
  }
}

/* Glassmorphism and Custom Hero Card Shapes */
.glass-panel {
  background: rgba(255, 255, 255, 0.94);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
}

.glass-nav {
  background: rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
}

/* Clip paths for the three sections shown in image 2 */
@media (min-width: 1024px) {
  /* Left panel: angled right edge (slants right to left downwards or left to right) */
  .polygon-left-card {
    clip-path: polygon(0 0, 100% 0, 88% 100%, 0 100%);
  }

  /* Center panel: inverted trapezoid (wider at top, narrower at bottom) */
  .polygon-center-card {
    clip-path: polygon(7% 0, 93% 0, 100% 100%, 0% 100%);
  }

  /* Right panel: angled left edge */
  .polygon-right-card {
    clip-path: polygon(12% 0, 100% 0, 100% 100%, 0% 100%);
  }
}
```

## File: `src/types.ts`


```ts
export interface NavItem {
  id: string;
  label: string;
  href: string;
}

export interface Reviewer {
  id: string;
  name: string;
  avatar: string;
  role?: string;
}

export interface VRFeature {
  id: string;
  title: string;
  description: string;
  badge?: string;
}
```
