# Tasty Heiane Restaurant Website

A complete, responsive restaurant website for "Tasty Heiane" inspired by teasty.no design.

## Features

- **Dark Modern Design**: Inspired by teasty.no with dark background, large images, and clear sections
- **Fully Responsive**: Works perfectly on mobile, tablet, and desktop devices
- **8 Menu Categories**: Complete menu with all required sections
- **Sticky Navigation**: Fixed top menu with smooth scrolling
- **Card-Based Menu Display**: Beautiful product cards with images, descriptions, and prices
- **Mobile Hamburger Menu**: Collapsible navigation for small screens
- **Minimal JavaScript**: Only essential JavaScript for mobile menu and smooth scrolling

## Menu Categories

1. **Rulle meny** - Wraps and rolls
2. **Pita meny** - Pita bread dishes
3. **Tallerken meny** - Plate meals
4. **Finger mat meny** - Finger foods and appetizers
5. **Pizza meny** - Italian-style pizzas
6. **Drikke meny** - Beverages
7. **Burger meny** - Burgers
8. **Ekstra meny** - Extra sides and additions

## File Structure

```
.
├── index.html          # Main HTML file
├── style.css           # All CSS styles
├── script.js           # JavaScript for interactivity
├── README.md           # This file
├── plans/              # Planning documents
│   └── website-plan.md # Detailed project plan
└── images/             # Image assets
    ├── favicon.ico     # Website icon
    └── (placeholder images)
```

## Design Specifications

### Color Palette
- Background: `#0f0f0f` (dark)
- Cards: `#1e1e1e`
- Text: `#ffffff` (primary), `#cccccc` (secondary)
- Accent: `#ff6b35` (orange)

### Typography
- Primary: Inter (sans-serif)
- Headings: Poppins (semi-bold)

### Layout
- Container max-width: 1200px
- Grid-based menu items (3 columns desktop, 2 tablet, 1 mobile)
- Flexbox for navigation and sections

## How to Use

### Viewing the Website
Simply open `index.html` in any modern web browser.

### Customizing Content

#### Changing Menu Items
Each menu item follows this structure:
```html
<div class="menu-item">
    <img src="images/produkt1.jpg" alt="Product Name">
    <h3>Product Name</h3>
    <p>Short description</p>
    <span class="price">129 kr</span>
</div>
```

To add/update items:
1. Replace the image path in `src="images/..."`
2. Update the product name in `<h3>`
3. Update the description in `<p>`
4. Update the price in `<span class="price">`

#### Adding New Sections
1. Add a new `<section>` with unique ID
2. Add navigation link to the navbar
3. Follow the existing section structure

#### Changing Colors
Edit the CSS variables in `style.css`:
```css
:root {
    --primary-bg: #0f0f0f;
    --accent-color: #ff6b35;
    /* ... other variables */
}
```

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- Optimized images (using Unsplash placeholders)
- Minified CSS and JavaScript (ready for production)
- Lazy loading for images (optional)
- Responsive images with appropriate sizes

## Accessibility

- Semantic HTML structure
- ARIA labels where needed
- Keyboard navigation support
- Screen reader compatible
- Proper color contrast ratios

## Deployment Options

### GitHub Pages
1. Push to GitHub repository
2. Enable GitHub Pages in repository settings
3. Website will be available at `https://username.github.io/repository`

### Netlify/Vercel
1. Drag and drop folder to Netlify
2. Connect GitHub repository for continuous deployment
3. Add custom domain (optional)

### Traditional Hosting
Upload all files to your web server via FTP/SFTP.

## Credits

- Design inspired by [teasty.no](https://teasty.no)
- Images from [Unsplash](https://unsplash.com)
- Icons from [Font Awesome](https://fontawesome.com)
- Fonts from [Google Fonts](https://fonts.google.com)

## License

This project is created for educational/demonstration purposes. Feel free to use and modify for your own restaurant website.

## Contact

For questions or support, please refer to the project documentation in `plans/website-plan.md`.