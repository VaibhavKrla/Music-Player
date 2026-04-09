# EchoBR Music Player

A sleek and modern web-based music player built with **React 19** and **Vite 8**. EchoBR allows users to seamlessly browse a library of high-quality tracks, manage playback, and curate personalized playlists.

## 🎵 Key Features

- **Dynamic Playback:** Control your music with play/pause, next/previous, and volume controls.
- **Progress Tracking:** Interactive progress bar for easy navigation within tracks.
- **Song Library:** Explore a curated list of tracks with metadata like artist and duration.
- **Custom Playlists:** Create, name, and delete playlists; add your favorite songs to them easily.
- **Local Persistence:** Your playlists are automatically saved in the browser's local storage.
- **Responsive UI:** A clean, intuitive interface that works beautifully across different screen sizes.

## 🚀 Setup Instructions

Follow these steps to get the project running locally:

### Prerequisites

- **Node.js:** Ensure you have the latest LTS version installed.
- **npm:** Typically comes bundled with Node.js.

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd Music-Player
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### How to Run

1. Start the development server:
   ```bash
   npm run dev
   ```

2. Open your browser and navigate to the address shown in the terminal (usually `http://localhost:5173`).

### Building for Production

To create an optimized production build, run:
```bash
npm run build
```

## 🛠️ Tech Stack

- **React 19:** Frontend framework for building interactive UI.
- **Vite 8:** Lightning-fast build tool and development server.
- **React Router 7:** Handling navigation between 'All Songs' and 'Playlists'.
- **Context API:** Global state management for an uninterrupted music experience.
- **LocalStorage:** Persistent storage for user playlists.
