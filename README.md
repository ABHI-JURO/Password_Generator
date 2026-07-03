# 🔐 Password Generator

A clean, interactive **Password Generator** built with **React 19** and **Tailwind CSS v4**, developed as part of a React learning series. Instantly generates secure passwords with customizable length and character options.

---

## 🚀 Live Demo

> Run locally with `npm run dev` and open [http://localhost:5173](http://localhost:5173)

---

## ✨ Features

- 🔢 **Adjustable Length** — Slider to set password length from **6 to 20** characters
- 🔡 **Uppercase & Lowercase Letters** — Always included by default
- 🔢 **Numbers Toggle** — Optionally include digits `0–9`
- 🔣 **Special Characters Toggle** — Optionally include `!@#$%^&*()`
- 📋 **One-Click Copy** — Instantly copies the generated password to clipboard
- ⚡ **Auto-Generate** — Password regenerates automatically whenever settings change

---

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| [React](https://react.dev/) | ^19.2.6 | UI Framework |
| [Vite](https://vitejs.dev/) | ^8.0.12 | Build Tool & Dev Server |
| [Tailwind CSS](https://tailwindcss.com/) | ^4.3.0 | Styling |
| [@tailwindcss/vite](https://tailwindcss.com/docs/installation/using-vite) | ^4.3.0 | Vite integration for Tailwind CSS v4 |

---

## 🧠 React Concepts Demonstrated

This project is a hands-on practice of core React hooks:

| Hook | Usage |
|---|---|
| `useState` | Manages state for password, length, and toggle options |
| `useCallback` | Memoizes `passwordGenerator` and `copyPasswordToClipboard` to avoid unnecessary re-renders |
| `useEffect` | Triggers password regeneration whenever `length`, `numAllow`, or `charAllow` changes |
| `useRef` | Holds a reference to the password input field for programmatic text selection on copy |

---

## 📁 Project Structure

```
02.small_react_project/
├── public/
│   └── favicon.svg
├── src/
│   └── App.jsx          # Main component with all logic and UI
│   └── main.jsx         # React DOM entry point
├── index.html           # HTML shell
├── vite.config.js       # Vite + React plugin configuration
├── eslint.config.js     # ESLint rules
└── package.json
```

---

## ⚙️ Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or above recommended)
- npm

### Installation & Run

```bash
# 1. Clone the repository
git clone https://github.com/ABHI-JURO/Password_Generator.git

# 2. Navigate into the project folder
cd Password_Generator

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

Open your browser and visit **http://localhost:5173**

---

## 🔍 How It Works

1. The `passwordGenerator` function builds a character pool starting with all letters.
2. If **Numbers** is checked, digits `0–9` are added to the pool.
3. If **Special Characters** is checked, `!@#$%^&*()` are added to the pool.
4. It loops `length` times, picking a random character from the pool each iteration.
5. The generated password is stored in state and displayed in the input field.
6. Clicking **Copy** uses the Clipboard API to copy the password and highlights it via `useRef`.

---

## 📜 Available Scripts

```bash
npm run dev      # Start dev server (hot reload)
npm run build    # Build for production
npm run preview  # Preview the production build
npm run lint     # Run ESLint
```

---

## 🎓 Learning Context

This project is **#02** in a personal React learning series:

```
05.LEARNING REACT/
├── 01. ...
├── 02. small_react_project  ← You are here
├── 03. ...
```

The focus of this project was to get comfortable with:
- Managing multiple pieces of state
- Using `useCallback` for performance optimization
- Using `useEffect` for reactive side effects
- Manipulating the DOM via `useRef`

---

## 📄 License

This project is open source and available for personal learning and reference.

---

> Made with ❤️ while learning React
