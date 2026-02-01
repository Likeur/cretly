# Cretly AI

Cretly AI is a cutting-edge, futuristic AI chat interface designed with a focus on premium aesthetics, fluid animations, and a seamless user experience. Built with the latest web technologies, it provides a high-end environment for interacting with advanced AI models.

![Cretly AI Interface](https://raw.githubusercontent.com/Likeur/cretly/main/public/favicon.ico) *<!-- Placeholder for a real screenshot if available -->*

## ✨ Features

- **Premium Interface**: A modern "Dark Glassmorphism" design with vibrant gradients and subtle micro-animations.
- **Dynamic Sidebar**:
  - **Fluid Transitions**: Smooth width transitions with smart layout adjustments.

- **Advanced Chat Input**:
  - Multi-functional input with support for attachments, settings, and options.
  - Integrated **Voice Control** with a dynamic waveform animation.
- **Modular Architecture**: Built with highly reusable Vue components and a customized Tailwind CSS 4 design system.

## 🛠️ Tech Stack

- **Framework**: [Nuxt 3](https://nuxt.com/) (Vue 3 Composition API)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **State Management**: Vue Reactive Refs (Lifted state for global layout control)
- **Icons**: Lucide-inspired SVG components
- **Animations**: CSS Transitions & Vue `<Transition>` components

## 🚀 Getting Started

### Prerequisites

- Node.js (Latest LTS version recommended)
- npm or yarn

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Likeur/cretly.git
   cd cretly
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Run the development server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser to see the result.

### Building for Production

```bash
npm run build
```

## 📐 Project Structure

```text
app/
├── assets/          # Global styles and CSS variables
├── components/      # Reusable UI components (SideBar, TopHeader, MainContent, etc.)
├── app.vue          # Root application component
public/              # Static assets (images, favicon, etc.)
nuxt.config.ts       # Nuxt configuration
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

Built with ❤️ by [Likeur](https://github.com/Likeur)
