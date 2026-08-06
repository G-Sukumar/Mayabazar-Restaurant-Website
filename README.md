# Mayabazar Family Restaurant Website

A modern, premium, mobile-first website for Mayabazar Family Restaurant located in Pileru, Andhra Pradesh. The website is designed to highlight the authentic dining experience, menu specialties, and drive customer conversions (calls, orders, and visits).

## 🚀 Technologies Used
- **HTML5**: Semantic structure and accessibility.
- **Vanilla CSS3**: Custom design system, CSS variables, flexbox/grid layouts, and responsive design.
- **Vanilla JavaScript**: Mobile menu toggling, smooth scrolling, FAQ accordion, and scroll reveal animations.
- **FontAwesome**: Scalable vector icons.
- **Google Fonts**: Custom typography (Playfair Display & Poppins).

## 📁 Project Structure
```text
/
├── index.html       # Main HTML file containing all sections
├── styles.css       # Custom styling and theming
├── script.js        # UI logic and animations
├── images/          # High-quality AI-generated imagery
├── .gitignore       # Files and folders ignored by git
├── .env.example     # Template for environment variables (if needed later)
└── README.md        # Project documentation
```

## 🛠️ How to Run Locally
Since this is a static website, no build step or package manager is required. 

1. **Option 1 (Directly in Browser):**
   Simply double-click the `index.html` file to open it in your default web browser.

2. **Option 2 (Using a Local Server):**
   If you have Node.js installed, you can use `serve` to host it locally:
   ```bash
   npx serve .
   ```
   Then navigate to `(https://mayabazar-pi.vercel.app/)` in your browser.

## ⚙️ Deployment
This static website is ready to be deployed directly to GitHub Pages, Vercel, Netlify, or any traditional web host.

**To deploy to GitHub Pages:**
1. Push this repository to GitHub.
2. Go to your repository **Settings** > **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` (or `master`) branch and click **Save**.
5. Your site will be live in a few minutes!

## 📝 Environment Variables
If you plan to integrate third-party services (like a Google Maps API for the location section or a backend service for the contact form), copy `.env.example` to `.env` and fill in your keys. Note that `.env` is ignored by Git to keep your secrets safe.
