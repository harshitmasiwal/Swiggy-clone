# Swiggy Clone

This project is a **feature-rich front-end clone of Swiggy**, a popular food delivery platform. It is built with modern web technologies like **React, Vite, and Tailwind CSS**, and integrates with a live API to provide real-time restaurant data.  

The application replicates the **core user experience** of Swiggy — including browsing restaurants, viewing detailed menus, searching for food items, and managing a shopping cart.

## ✨ Key Features

- **Live Data:** Fetches and displays real-time restaurant information using a live API.  
- **Dynamic UI:** Components adapt and render dynamically based on API responses.  
- **Restaurant Discovery:** Browse a wide range of restaurants on the home page.  
- **Detailed Menus:** Explore a restaurant’s menu, ratings, and details.  
- **Search Functionality:** Quickly search for restaurants or specific dishes.  
- **Cart Management:** Add, remove, and manage food items in the cart.  
- **Centralized State Management:** Powered by Redux Toolkit for efficiency and scalability.  
- **Shimmer Effects:** Smooth loading placeholders while fetching data.  
- **Responsive Design:** Optimized for desktop, tablet, and mobile devices.  
- **Seamless Navigation:** Built with React Router for multi-page navigation.  

## 🛠️ Tech Stack

- **Frontend:**
  - React v19  
  - React Router v7  
  - Redux Toolkit (State Management)  
  - Tanstack Query (Data Fetching & Caching)  
  - Tailwind CSS v4 (Styling)  
  - Swiper (Carousels)  
  - React Icons (Icons)  

- **Build Tool:** Vite  
- **Linting & Formatting:** ESLint + Prettier  

## 🚀 Getting Started

Follow these steps to run the project locally:  

### Prerequisites
- Node.js (v22 or later)  
- npm, yarn, or bun  

### Installation

1. Clone the repository:  
   ```sh
   git clone https://github.com/harshitmasiwal/Swiggy-clone.git
   ```
2. Install dependencies:  
   ```sh
   npm install
   ```

### Proxy Server Setup

To fetch live data from the Swiggy API, you must first enable temporary access to the proxy server:  
1. Visit [Proxy Server Demo](https://cors-anywhere.herokuapp.com/corsdemo)  
2. Click **“Request temporary access to the demo server.”**  
3. After enabling, the app will be able to fetch data from Swiggy’s API.  

⚠️ Without this step, the project will not work.  

### Running the Application

To start the development server:  
```sh
npm run dev
```
App will be available at `http://localhost:5173`.

## 📂 Project Structure

```
.
├── public
│   └── swiggy-1.svg
├── src
│   ├── api
│   ├── assets
│   ├── components
│   ├── context
│   ├── data
│   ├── Pages
│   └── utils
├── .gitignore
├── index.html
├── package.json
└── vite.config.js
```

- **`src/api`** → API call logic  
- **`src/assets`** → Fonts, images, and static assets  
- **`src/components`** → Reusable UI components  
- **`src/context`** → Redux store & slices  
- **`src/data`** → Static sample data  
- **`src/Pages`** → Application pages (Home, Restaurant, Cart, etc.)  
- **`src/utils`** → Helper functions  

## 🤝 Contributing

Contributions are welcome!  
1. Fork the repository  
2. Create a feature branch (`git checkout -b feature/NewFeature`)  
3. Commit your changes (`git commit -m 'Add NewFeature'`)  
4. Push to your branch (`git push origin feature/NewFeature`)  
5. Open a Pull Request  

---

**Copyright © 2025  
Harshit**  
