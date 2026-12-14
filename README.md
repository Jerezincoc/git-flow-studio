# 🚀 Git Flow Studio

**Interactive Git Command Documentation** — a modern, structured and practical reference for everyday Git usage.

<p align="center">
  <img src="https://img.shields.io/badge/React-18-blue?logo=react" />
  <img src="https://img.shields.io/badge/TypeScript-5-blue?logo=typescript" />
  <img src="https://img.shields.io/badge/Vite-Build-purple?logo=vite" />
  <img src="https://img.shields.io/badge/Status-Active-success" />
  <img src="https://img.shields.io/badge/License-MIT-green" />
</p>

🔗 **Live demo:** [git-flow-studio.vercel.app](https://git-flow-studio.vercel.app)

## ✨ About The Project

Git Flow Studio is an interactive Git documentation platform built to provide:

- 📘 Clear command explanations
- 🔎 Real-world usage examples
- 🧠 Practical "when not to use" guidance
- 🏷 Organized categories for fast filtering
- ⚡ Instant search

Designed to be both a learning tool and a day-to-day reference.

## 🖥️ Features

- Organized by categories (Basics, Branching, Remote, Info, Undoing)
- Advanced commands included (rebase, bisect, worktree, submodule, etc.)
- Syntax + examples + variations
- Related commands cross-linking
- Fast search dialog

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| React | UI rendering |
| TypeScript | Type safety |
| Vite | Build tool |
| Tailwind CSS | Styling |
| shadcn/ui (Radix UI) | Accessible UI components |
| Vitest | Unit tests |
| Playwright | End-to-end tests |

## 📦 Installation

```bash
git clone https://github.com/Jerezincoc/git-flow-studio.git
cd git-flow-studio
npm install
npm run dev
```

Open http://localhost:5173 in your browser.

### Production build

```bash
npm run build
npm run preview
```

### Tests

```bash
npm test          # unit tests (Vitest)
npm run test:e2e  # end-to-end tests (Playwright)
```

## 📁 Project Structure

```text
src/
├── components/   # Reusable UI components
├── data/         # Git commands source file
├── pages/        # Main application pages
├── App.tsx
└── main.tsx
```

## ➕ Adding New Commands

All commands are defined in `src/data/commands.ts`. Add a new object to the `commands` array:

```ts
{
  id: "example",
  name: "git example",
  description: "Description here",
  syntax: "git example",
  category: "basics",
  uses: [],
  variations: [],
  examples: [],
  whenNotToUse: [],
  relatedCommands: []
}
```

## 🎯 Vision

Evolve Git Flow Studio into a complete Git reference hub: a learning companion for developers, a fast lookup tool for professionals and a structured Git knowledge base.

## 🚀 Future Improvements

- Multi-tag system
- Difficulty levels (Beginner / Intermediate / Advanced)
- Command comparison mode
- Internationalization (EN / PT)

## 📜 License

MIT License — free to use, modify and distribute.

## 👤 Author

Developed by [Jerezincoc](https://github.com/Jerezincoc).
