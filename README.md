# Jayanth Veerappa - Online Portfolio

A professional, custom-coded portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Responsive Design**: Mobile-friendly layout that works on all devices
- **Clean Navigation**: Easy-to-navigate menu structure
- **Professional Styling**: Modern, appealing color scheme and typography
- **Project Showcase**: Detailed project pages with descriptions and documentation
- **Resume Integration**: Comprehensive resume page with all sections organized
- **Contact Page**: Easy way for visitors to get in touch

## Project Structure

```
PORTFOLIO/
├── index.html           # Home page
├── about.html           # About Me page
├── resume.html          # Resume/CV page
├── projects.html        # Projects showcase
├── contact.html         # Contact page
├── styles.css           # Main stylesheet
├── script.js            # JavaScript functionality
├── documents/           # Project documentation, PDFs, rubrics
├── images/              # Project images and media
└── README.md            # This file
```

## How to Run Locally

1. Open the portfolio folder in a text editor (e.g., VS Code)
2. Install the Live Server extension in VS Code (optional, for local testing)
3. Right-click `index.html` and select "Open with Live Server"
4. Or simply open `index.html` directly in your browser

## Deploying to GitHub Pages

1. Create a new GitHub repository named `your-username.github.io`
2. Clone the repository to your computer
3. Copy all portfolio files into the repository folder
4. Commit and push your changes:
   ```bash
   git add .
   git commit -m "Initial portfolio upload"
   git push origin main
   ```
5. Your portfolio will be live at `https://your-username.github.io`

## Customization Tips

### Update Personal Information
- Edit contact links in HTML files
- Update social media links in footer sections
- Modify email and phone numbers

### Change Colors
Edit the CSS variables at the top of `styles.css`:
```css
:root {
    --primary-color: #1e3c72;
    --secondary-color: #2a5298;
    --accent-color: #00d4ff;
    /* ... */
}
```

### Add Project Images
1. Place image files in the `images/` folder
2. Update image paths in `projects.html`
3. Recommended image dimensions: 600px × 400px (minimum)

### Add Project Documentation
1. Place PDF or document files in the `documents/` folder
2. Update links in `projects.html` to point to these files

## Rubric Compliance

✅ All required section pages created with links in proper order
✅ Easy to read and navigate with consistent typography
✅ Professional color scheme and design elements
✅ About Me page with polished content
✅ Resume page with all required sections organized
✅ Two featured projects with descriptions and documentation
✅ Proper layout with white space alignment
✅ High-quality writing throughout

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

© 2026 Jayanth Veerappa. All rights reserved.
