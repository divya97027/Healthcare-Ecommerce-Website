# 🏥 HealthCart — Healthcare E-commerce Website

A full-stack healthcare e-commerce web application built with **React + Vite + Tailwind CSS**.

## 🌟 Features

- **Health Topics** — Browse expert articles on Diabetes, Heart Health, Nutrition, etc.
- **Products** — Shop medicines, supplements, devices, skincare with filters & search
- **Services** — Book lab tests, consult doctors, emergency care
- **Community** — Read & post health stories, expert articles
- **Cart** — Add items, manage quantities, animated cart drawer
- Fully **responsive** design (mobile + desktop)
- **Dark theme** with teal/orange accent color system

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + Vite |
| Routing | React Router DOM v6 |
| Styling | Tailwind CSS 3 |
| State | React Context API + useReducer |
| Icons | Lucide React |
| Fonts | Playfair Display + DM Sans |

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/yourusername/healthcart.git
cd healthcart

# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build
```

## 📂 Project Structure

```
src/
├── components/
│   ├── Navbar.jsx        # Navigation with search
│   ├── Footer.jsx        # Footer with links
│   ├── ProductCard.jsx   # Product card with add to cart
│   └── CartDrawer.jsx    # Sliding cart panel
├── context/
│   └── CartContext.jsx   # Global cart state
├── data/
│   └── products.js       # Mock product/service data
├── pages/
│   ├── Home.jsx          # Landing page
│   ├── Products.jsx      # Product listing with filters
│   ├── Services.jsx      # Healthcare services
│   ├── Community.jsx     # Community forum
│   └── Topics.jsx        # Health articles
├── App.jsx               # Router & layout
├── main.jsx              # Entry point
└── index.css             # Global styles + Tailwind
```

## 📸 Pages

- `/` — Home with hero, services, products, topics, community previews
- `/products` — Full product listing with category + price filters
- `/services` — Healthcare services (lab tests, doctor consult, etc.)
- `/community` — Community posts + trending topics
- `/topics` — Health topic library + articles

## 🎨 Design System

- **Primary**: Teal (`#14b8a6`)
- **Accent**: Orange (`#f97316`)
- **Background**: Deep Navy (`#0a1628`)
- **Font Display**: Playfair Display
- **Font Body**: DM Sans

---

Made with ❤️ for better healthcare in India
