# OSPACE  
  
OSPACE is a Next.js application that provides a desktop-like experience on the web. 
Users can create their own "planet" and build a customizable desktop environment. 
  
## Tech Stack  
  
### Frontend  
[![frontend](https://go-skill-icons.vercel.app/api/icons?i=nextjs,tailwind,shadcn,&perline=8&theme=light)](https://skillicons.dev) 
  
### Backend  
[![backend](https://go-skill-icons.vercel.app/api/icons?i=hono,drizzle,turso,betterauth&perline=8&theme=light)](https://skillicons.dev) 
  
### Validation & Type Safety  
- **Valibot 1.1.0** - Schema validation  

[![validation & type safety](https://go-skill-icons.vercel.app/api/icons?i=typescript&perline=8&theme=light)](https://skillicons.dev) 
  
### Internationalization  
- **i18next 25.6.0** - Multi-language support (Japanese & English)
  
### Development Tools  
[![development tools](https://go-skill-icons.vercel.app/api/icons?i=bun,biome,&perline=8&theme=light)](https://skillicons.dev) 
  


## Feature Details

### 🖥️ Desktop & Window Management
- Supports up to **4 virtual desktops**
- Grid-based **drag & drop** placement
- Memo / Browser / Folder / Help windows support  
  **moving, resizing, and bring-to-front**
- Unsaved-change reminder with **Save / Revert** actions for safe editing
- Fixed control panel keeps essential controls visible at all times

---

### 🌐 App Creation & Built-in Browser
- Generate a **web app icon** from any URL with one click
- Automatic favicon fallback when fetching fails
- Generated apps can be placed on desktops or inside folders
- Double-click to open the in-app browser window

---

### 📝 Rich Memos
- TipTap-based **rich text editor**
- Create memos in custom colors
- Supports **dragging, resizing, and z-index control**
- Memo content is saved as part of the desktop state

---

### 📁 Folders & Nesting
- Create folders and store apps or other folders via drag & drop
- Displays a **badge showing the number of items** inside
- Items can be **sorted and nested** within the folder window
- Circular nesting is prevented with built-in guard logic

---

### 🌟 Stamps & Decorations
- Place decorative image stamps anywhere on the desktop
- Optional speech-bubble tooltip for attaching text
- Choose from **9 backgrounds**, brightness overlays, and multiple fonts  
  → Customize your desktop to feel like your own “planet”

---

### 🔒 Visibility & User Identity
- Sign in with Google OAuth to receive a unique `osName`
- Switch **Public / Private** visibility per desktop
- When public, viewers can see the owner’s username and avatar

---

### 🌍 Internationalization & Onboarding
- Full **English / Japanese** support via i18next
- Onboarding flow for first-time users:
  - Background selection  
  - Font selection  
  - Visibility settings  
- Helps users understand the system quickly with minimal learning cost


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

