# 😂 Meme Generator
A React + Vite mini app that lets you create custom memes by adding top and bottom text to random meme images. It demonstrates API data fetching, controlled form inputs, and state management with a clean CSS layout.

## ✨ Features
- Fetch random meme images from the Imgflip API
- Add custom top and bottom text to any meme
- Classic meme styling with Impact font and text shadows
- Simple, responsive UI with a purple gradient header
- Vite-powered dev setup

## 🚀 Getting Started
Install dependencies:
```
npm install
```

Run the dev server:
```
npm run dev
```

Build for production:
```
npm run build
```

Preview the production build:
```
npm run preview
```
## 🗂️ Project Structure
- `App.jsx`: app shell that renders `Header` and `Main`
- `components/Header.jsx`: app header with logo and branding
- `components/Main.jsx`: meme form, image display, and text overlay logic
- `index.jsx`: React entry point
- `index.css`: global styles including meme text effects
- `images/`: app assets (troll face logo)

## 🛠️ Customization
- Update default meme text in `Main.jsx`
- Adjust the meme text styling in `index.css`
- Tweak the header gradient colors in `index.css`
- Replace the logo in `images/`

## 🧰 Tech Stack
- React
- Vite
- CSS
- Imgflip API

## 🙌 Acknowledgements
Built as part of the Scrimba React course.
