# OSPACE  
  
OSPACE is a Next.js application that provides a desktop-like experience on the web. 
Users can create their own "planet" and build a customizable desktop environment. 
  
## Tech Stack  
  
### Frontend  
[![My Skills](https://go-skill-icons.vercel.app/api/icons?i=nextjs,tailwind,shadcn,&perline=8&theme=light)](https://skillicons.dev) 
  
### Backend  
[![My Skills](https://go-skill-icons.vercel.app/api/icons?i=hono,drizzle,turso,betterauth&perline=8&theme=light)](https://skillicons.dev) 
  
### Validation & Type Safety  
- **Valibot 1.1.0** - Schema validation  

[![My Skills](https://go-skill-icons.vercel.app/api/icons?i=typescript&perline=8&theme=light)](https://skillicons.dev) 
  
### Internationalization  
- **i18next 25.6.0** - Multi-language support (Japanese & English)
  
### Development Tools  
[![My Skills](https://go-skill-icons.vercel.app/api/icons?i=bun,biome,&perline=8&theme=light)](https://skillicons.dev) 
  
## Key Features  
  
### 1. Desktop Management  
- Create up to 4 desktops 
- Drag & drop app placement  
- Save desktop order  
  
### 2. Applications  
- **Notes App** - With rich text editor
- **Browser App** - Turn websites into apps  
- **Folders** - Organize apps  
- **Stamps** - Text placeable on desktop  
  
### 3. Customization  
- 9 background themes 
- Multiple font options 
- Public/Private settings  
  
### 4. Authentication & User Management  
- Google OAuth authentication 
- Unique planet name (osName) 
- Initial onboarding flow 
  
## Directory Structure  
  
```
ospace-new/  
├── src/  
│   ├── app/  
│   │   └── [lang]/              # Multi-language routing  
│   │       ├── layout.tsx       # Root layout  
│   │       └── os/[osName]/     # Desktop page  
│   │           └── page.tsx     # Main page component  
│   ├── components/  
│   │   ├── os/                  # Desktop-related components  
│   │   │   ├── Desktop.tsx      # Desktop main component  
│   │   │   ├── VirtualDesktopTab.tsx  
│   │   │   ├── ContextMenu.tsx  # Right-click menu  
│   │   │   ├── dialog/          # Dialog components  
│   │   │   ├── window/          # Window components  
│   │   │   └── hooks/           # Custom hooks  
│   │   └── ui/                  # Common UI components  
│   ├── server/  
│   │   ├── routes/              # API routes  
│   │   │   ├── desktop.public.routes.ts  
│   │   │   └── desktop.authed.routes.ts  
│   │   ├── schemas/             # Valibot schemas  
│   │   └── auth.ts              # Authentication config  
│   ├── db/  
│   │   ├── schema.ts            # Database schema  
│   │   └── index.ts             # DB connection  
│   ├── i18n/  
│   │   ├── client.ts            # i18n client  
│   │   └── locales/             # Translation files  
│   │       ├── en/  
│   │       └── ja/  
│   └── lib/  
│       └── hono-client.ts       # Type-safe API client  
├── migrations/                   # Database migrations  
├── package.json  
├── bun.lock  
└── drizzle.config.ts  
```
  
## Setup  
  
```bash  
# Install dependencies  
bun install  
  
# Configure environment variables  
cp .env.example .env  
  
# Run database migrations  
bun run db:migrate  
  
# Start development server  
bun run dev  
```


