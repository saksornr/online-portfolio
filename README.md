# Portfolio Website - Saksorn Ruangtanusak

An interactive portfolio website with fascinating gradient themes, showcasing AI research experience, publications, awards, and skills.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Interactive Elements**:
  - Animated gradient hero background that shifts colors
  - Floating profile image with hover effects
  - Smooth scrolling navigation
  - Animated sections that fade in on scroll
  - Rotating icon effects on hover
  - Typing effect on hero subtitle
  - Timeline animations with stagger effect
- **Fascinating Gradients**: Beautiful blue, purple, cyan, and pink gradient combinations throughout
- **Google Sans Flex Font**: Modern, clean typography
- **GitHub Pages Ready**: Static HTML/CSS/JS for easy deployment

## Files

- `index.html` - Main HTML structure
- `style.css` - Styling with fascinating gradient theme and Google Sans Flex font
- `script.js` - Interactive features and animations
- `profile.jpg` - Your profile picture (recommended: 500x500px or larger, square ratio)
- `main.tex` - Original LaTeX resume (source)

## Setup

**Important**: Add your profile picture as `profile.jpg` in the same directory as `index.html`. If you don't have one yet, you can:
- Use a placeholder image temporarily
- Remove the `<img>` tag from `index.html` line 32
- Or update the `src` attribute to point to your image file

## How to Deploy to GitHub Pages

### Method 1: Using GitHub Web Interface

1. Create a new repository on GitHub (e.g., `portfolio` or `your-username.github.io`)
2. Upload the following files to your repository:
   - `index.html`
   - `style.css`
   - `script.js`
   - `profile.jpg` (your profile picture)
3. Go to your repository Settings
4. Scroll down to "Pages" section
5. Under "Source", select "main" branch and "/" (root) folder
6. Click "Save"
7. Your site will be published at `https://your-username.github.io/repository-name/`

### Method 2: Using Git Command Line

```bash
# Initialize git repository (if not already done)
git init

# Add all files
git add index.html style.css script.js profile.jpg README.md

# Commit files
git commit -m "Initial commit: Portfolio website"

# Add your GitHub repository as remote
git remote add origin https://github.com/your-username/your-repo-name.git

# Push to GitHub
git branch -M main
git push -u origin main

# Enable GitHub Pages in repository settings
```

### Method 3: For username.github.io repository

If you name your repository `your-username.github.io`, it will automatically be published at `https://your-username.github.io/` without needing to enable GitHub Pages manually.

## Local Development

To view the website locally:

1. Simply open `index.html` in your web browser
2. Or use a local server:
   ```bash
   # Python 3
   python -m http.server 8000

   # Then visit http://localhost:8000 in your browser
   ```

## Customization

### Changing Colors and Gradients

Edit the CSS variables in `style.css`:

```css
:root {
    --primary-blue: #0f4c81;
    --secondary-blue: #2563eb;
    --cyan: #06b6d4;
    --purple: #8b5cf6;
    --gradient-1: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
    --gradient-2: linear-gradient(135deg, #2563eb 0%, #06b6d4 50%, #8b5cf6 100%);
    /* ... other gradients */
}
```

The website uses multiple gradient combinations for different elements to create a fascinating visual experience.

### Adding/Removing Sections

1. Edit `index.html` to add or remove sections
2. Update navigation links in the navbar
3. Adjust `script.js` if needed for new interactive elements

### Updating Content

All content is in `index.html`. Simply edit the HTML to update:
- Contact information
- Research interests
- Experience details
- Publications
- Awards
- Skills
- Education

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Technologies Used

- HTML5
- CSS3 (with advanced animations, transitions, and gradient effects)
- Vanilla JavaScript (ES6+)
- Google Sans Flex Font
- Font Awesome 6.4.0 (icons)

## License

Feel free to use this template for your own portfolio. Attribution appreciated but not required.

## Contact

Saksorn Ruangtanusak (Harry)
- Email: saksorn.ruang@gmail.com
- LinkedIn: [linkedin.com/in/saksorn](https://www.linkedin.com/in/saksorn)
- Google Scholar: [Profile](https://scholar.google.com/citations?user=xvEb1Q0AAAAJ&hl=en)
