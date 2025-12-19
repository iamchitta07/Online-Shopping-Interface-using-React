# Shopping Cart Application

A React-based shopping cart application built with Vite, featuring a context API for state management.

## Project Overview

This is a modern React application that demonstrates:
- Component-based architecture
- Context API for state management
- Shopping cart functionality with modal display
- Product listing and management

## Prerequisites

Ensure you have one of the following package managers installed on your system:
- **Node.js & npm** (Node Package Manager)
- **Bun** (Fast JavaScript runtime)
- **Yarn** (Robust package manager)

## Installation & Running with npm (Node.js)

### Install Node.js
Download and install Node.js from [nodejs.org](https://nodejs.org/). This includes npm by default.

### Steps to Run

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173` (or another port if 5173 is in use).

3. **Build for production:**
   ```bash
   npm run build
   ```

4. **Preview production build:**
   ```bash
   npm run preview
   ```

5. **Run linting:**
   ```bash
   npm run lint
   ```

## Installation & Running with Bun

### Install Bun
Download and install Bun from [bun.sh](https://bun.sh/).

### Steps to Run

1. **Install dependencies:**
   ```bash
   bun install
   ```

2. **Start the development server:**
   ```bash
   bun run dev
   ```
   The application will be available at `http://localhost:5173` (or another port if 5173 is in use).

3. **Build for production:**
   ```bash
   bun run build
   ```

4. **Preview production build:**
   ```bash
   bun run preview
   ```

5. **Run linting:**
   ```bash
   bun run lint
   ```

## Installation & Running with Yarn

### Install Yarn
You can install Yarn globally using npm:
```bash
npm install -g yarn
```

Or download from [yarnpkg.com](https://yarnpkg.com/).

### Steps to Run

1. **Install dependencies:**
   ```bash
   yarn install
   ```

2. **Start the development server:**
   ```bash
   yarn dev
   ```
   The application will be available at `http://localhost:5173` (or another port if 5173 is in use).

3. **Build for production:**
   ```bash
   yarn build
   ```

4. **Preview production build:**
   ```bash
   yarn preview
   ```

5. **Run linting:**
   ```bash
   yarn lint
   ```

## Available Scripts Summary

| Command | Description |
|---------|-------------|
| `dev` | Start the development server with hot reload |
| `build` | Create an optimized production build |
| `preview` | Preview the production build locally |
| `lint` | Check code for linting errors |

## Project Structure

```
src/
├── components/
│   ├── Cart.jsx          # Cart component
│   ├── CartModal.jsx     # Cart modal display
│   ├── Header.jsx        # Header component
│   ├── Product.jsx       # Product component
│   └── Shop.jsx          # Shop component
├── store/
│   └── shopping-cart-context.jsx  # Context API setup
├── App.jsx              # Main App component
├── main.jsx             # Application entry point
├── index.css            # Global styles
└── dummy-products.js    # Mock product data
```

## Technologies Used

- **React 19** - UI library
- **Vite 4** - Build tool and dev server
- **Context API** - State management
- **ESLint** - Code linting

## Troubleshooting

- **Port already in use:** If port 5173 is already in use, Vite will automatically use the next available port.
- **Dependencies not installing:** Clear your package manager cache:
  - npm: `npm cache clean --force`
  - Yarn: `yarn cache clean`
  - Bun: `bun pm cache rm`
- **Hot reload not working:** Make sure you're running the dev server and check your browser console for errors.
