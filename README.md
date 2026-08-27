# TechMedic - Tech Service Business Website

A modern, responsive website for a tech services business built with React, TypeScript, and Tailwind CSS.

## 🌐 Live Demo
## 🌐 Live Demo
[https://techmedic-website.vercel.app](https://techmedic-website.vercel.app)

## 📸 Features

- **Responsive Design** - Mobile-first approach, works perfectly on all devices
- **Modern UI** - Clean, professional design using Tailwind CSS & shadcn/ui components
- **Services Showcase** - Display multiple service offerings with pricing
- **Contact Form** - Fully functional form with email integration (Formspree)
- **Navigation** - Smooth scrolling navigation with mobile menu
- **Icon Library** - Professional icons from Lucide React
- **Theme System** - Pre-built CSS variables for easy customization
- **Form Validation** - Client-side validation and error handling

## 🛠️ Tech Stack

- **Frontend**: React 18 with TypeScript
- **Styling**: Tailwind CSS + CSS Variables
- **Component Library**: shadcn/ui
- **Icons**: Lucide React
- **Build Tool**: Vite
- **Package Manager**: pnpm

## 📋 Dependencies

- React & React DOM 18.3
- Tailwind CSS 4.x
- shadcn/ui components (50+ pre-built components)
- Lucide React icons
- React Router for navigation
- Form handling and validation utilities

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- pnpm or npm

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/TechMedic.git
cd TechMedic
```

2. Install dependencies
```bash
pnpm install
# or
npm install
```

3. Start the development server
```bash
pnpm dev
# or
npm run dev
```

The site will be available at `http://localhost:5173`

### Building for Production
```bash
pnpm build
# or
npm run build
```

## 📁 Project Structure

```
src/
├── app/
│   ├── App.tsx                    # Main application component
│   └── components/
│       ├── figma/
│       │   └── ImageWithFallback.tsx   # Image component with fallback
│       └── ui/                         # shadcn/ui component library
├── imports/
│   └── TechMedic.png              # Logo and images
├── styles/
│   ├── globals.css                # Global styles
│   ├── theme.css                  # Theme customization
│   ├── tailwind.css               # Tailwind imports
│   └── fonts.css                  # Font definitions
└── main.tsx                        # React entry point
```

## 🎨 Customization

### Change Business Details
Edit `src/app/App.tsx`:
- Update phone number (line 488)
- Update email (line 503)
- Modify service descriptions
- Change navigation links

### Customize Colors
Edit `src/styles/theme.css` to change the color scheme.

### Update Services
Modify the `SERVICES` array in `App.tsx` to add/edit services.

### Change Logo
Replace `src/imports/TechMedic.png` with your logo.

## 📧 Contact Form Setup

The contact form uses [Formspree](https://formspree.io/). To set it up:

1. Go to formspree.io and sign up
2. Create a new form project
3. Copy the form ID
4. Update `FORMSPREE_ENDPOINT` in `App.tsx` (line 61)

## 🚀 Deployment

### Deploy to Vercel (Recommended)
1. Push to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Connect your GitHub repo
4. Vercel auto-deploys on every push

### Deploy to Netlify
1. Push to GitHub
2. Go to [netlify.com](https://netlify.com)
3. Connect your GitHub repo
4. Select "pnpm" as package manager
5. Build command: `pnpm build`
6. Publish directory: `dist`

## 📚 Learning Resources Used

- React Documentation
- Tailwind CSS Guide
- shadcn/ui Component Library
- TypeScript Handbook
- Vite Documentation

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- [shadcn/ui](https://ui.shadcn.com/) - Component library
- [Lucide React](https://lucide.dev/) - Icon library
- [Tailwind CSS](https://tailwindcss.com/) - Styling framework
- [Unsplash](https://unsplash.com/) - Stock photos

## 📧 Contact

For questions about this project, feel free to reach out!

---


**Built by Fahad Haque** - [LinkedIn](https://www.linkedin.com/in/fahad-haque-ab2715359) | [Email](mailto:fahadhaque0605@gmail.com) 
