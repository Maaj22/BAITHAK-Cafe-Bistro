# BAITHAK — THE ART OF COFFEE, CONVERSATIONS & GOOD TIMES

BAITHAK Café & Bistro is a multi-page café website that introduces the café, its menu, visual style and contact information through a warm, responsive browsing experience.

## About the Project

This website presents BAITHAK Café & Bistro and helps visitors explore its story, food and drinks, gallery, and contact details. Its Vintage & Retro-inspired visual style brings together Jaipur (Rajasthani) warmth and Japanese cultural influences.

## Website Pages

- **Home** - Hero section, café introduction and highlights, signature picks, testimonials, and calls to action.
- **About** - The café's story, journey, philosophy, and brand information.
- **Menu** - Food and beverage cards with item descriptions and prices.
- **Gallery** - A responsive grid of café images.
- **Contact** - A contact form, business information, and an embedded map.

## Features

- Responsive navigation for mobile and larger screens.
- Vintage and Retro-inspired design with Jaipur and Japanese influences.
- Home hero, café highlights, introduction, and testimonials.
- Menu cards with pricing.
- Responsive café image gallery.
- Contact form with labels and browser-side validation.
- Business information and an embedded map.
- Hover effects and keyboard focus indicators for interactive elements.
- Responsive page layouts for mobile, tablet, and desktop.

**Form note:** The contact form is a front-end demonstration. No backend or external form service is connected, so it does not send or store messages.

## Technologies Used

- HTML5
- Tailwind CSS v4
- Google Fonts: Playfair Display and DM Sans
- Font Awesome icons (loaded from its CDN)

The project does not use JavaScript.

## Project Structure

```text
.
|-- about.html
|-- contact.html
|-- gallery.html
|-- index.html
|-- menu.html
|-- .gitignore
|-- assets/
|   |-- images/
|   `-- logo/
|-- package.json
|-- package-lock.json
|-- src/
|   |-- input.css
|   `-- output.css
`-- README.md
```

`src/output.css` is the generated stylesheet linked by all five pages.
## Screenshots

Add project screenshots here when they are available. No screenshot files are currently included.

- **Home Page:** _Screenshot to be added_
- **About Page:** _Screenshot to be added_
- **Menu Page:** _Screenshot to be added_
- **Gallery Page:** _Screenshot to be added_
- **Contact Page:** _Screenshot to be added_

## Live Website

[Visit BAITHAK Café & Bistro](https://baithak-cafe-bistro.vercel.app/)

## GitHub Repository

[BAITHAK-Cafe-Bistro](https://github.com/Maaj22/BAITHAK-Cafe-Bistro)

## How to Run Locally

1. Clone the available [GitHub repository](https://github.com/Maaj22/BAITHAK-Cafe-Bistro), or download and extract the project ZIP.
2. Open the project folder in Visual Studio Code.
3. In the project folder terminal, install the dependencies:

   ```bash
   npm install
   ```

4. Build the Tailwind CSS output. `package.json` does not define a build script, so run the installed CLI directly in Windows PowerShell:

   ```powershell
   .\node_modules\.bin\tailwindcss.cmd -i .\src\input.css -o .\src\output.css
   ```

5. Open `index.html` in a browser to view the home page.

## Design Direction

The design uses a Vintage & Retro theme inspired by a fusion of Jaipur (Rajasthani) and Japanese culture. Playfair Display and DM Sans provide the project's serif and sans-serif typography, supported by a consistent cafe-inspired color palette.
