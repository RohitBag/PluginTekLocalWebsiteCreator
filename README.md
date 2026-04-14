# PluginTek Local Website Creator 🚀

**The zero-database, browser-based "CMS Lite" for lightning-fast static website generation.**

PluginTek Local Website Creator is a lightweight, local-first CMS designed for building, previewing, and exporting production-ready static websites directly from your browser. It eliminates the need for complex database setups, using a robust JSON-based state engine and browser storage.

---

## ✨ Key Features

- 🏗 **Section-Based Builder**: Create professional landing pages using pre-defined sections (Hero, About, Contact, Testimonials, etc.).
- 📂 **Multi-Page Management**: Seamlessly add and manage multiple pages within a single project.
- 🖼 **Base64 to Assets**: Automatically extracts embedded Base64 images into physical asset files during export.
- 💾 **Local-First Persistence**: Progress is auto-saved to `localStorage`. Use **ZIP Save/Restore** for full project backups and portability.
- 🌓 **Mode Syncing**: Real-time dark/light mode previewing to ensure your site looks great in every theme.
- ⚡ **Production Ready**: One-click "Save Locally" generates a structured ZIP with clean HTML/CSS and an organized `/assets` folder.

## 🛠 Tech Stack

- **Framework**: [Next.js 15+](https://nextjs.org/) (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **State Management**: React Context API (SiteContext)
- **Styling**: Vanilla CSS (Premium, modern aesthetics)
- **Icons**: [Lucide React](https://lucide.dev/)

## 🚀 Getting Started

### Prerequisites
- Node.js v18+ 
- NPM / PNPM / Bun

### Installation
```bash
npm install
```

### Run Locally
```bash
npm run dev -- --port 3001
```
Open [http://localhost:3001](http://localhost:3001) to start building.

## ⚙️ How it Works

1. **Design**: Use the Admin Shell (Split Pane) to edit content on the left and see real-time updates on the right.
2. **Save**: Click **"Save locally"** to download a ZIP of your entire project.
3. **Restore**: Drop a previously saved ZIP into the **"Restore"** tool to pick up exactly where you left off.
4. **Deploy**: The exported ZIP contains standard HTML/CSS files—simply upload them to any static host (GitHub Pages, Vercel, Netlify).

---

*Built with ❤️ by Antigravity AI for the PluginTek Ecosystem.*
