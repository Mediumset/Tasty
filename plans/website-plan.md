# Tasty Heiane Restaurant Website Plan

## Project Overview
Create a complete website for restaurant "Tasty Heiane" inspired by teasty.no design with dark theme, modern style, and responsive layout.

## Requirements Analysis

### Design Requirements
- Dark theme (inspired by teasty.no)
- Modern style with large images and clear sections
- Responsive design (mobile + desktop)
- Sticky top menu
- Smooth scrolling between sections
- Card-based menu display

### Technical Requirements
- Mostly HTML and CSS
- Minimal JavaScript only if necessary (e.g., mobile menu)
- 8 menu categories with separate sections
- Product structure with specific HTML format
- Simple file structure

### Menu Categories
1. Rulle meny
2. Pita meny
3. Tallerken meny
4. Finger mat meny
5. Pizza meny
6. Drikke meny
7. Burger meny
8. Ekstra meny

## File Structure
```
project/
├── index.html
├── style.css
├── script.js (optional)
└── images/
    ├── produkt1.jpg
    ├── produkt2.jpg
    └── ... (placeholder images)
```

## HTML Structure Design

### Navigation
- Sticky navbar with logo and menu links
- Hamburger menu for mobile
- Smooth scroll to sections

### Hero Section
- Full-width background image
- Restaurant name and tagline
- Call-to-action button to menu

### Menu Sections
Each section follows this structure:
```html
<section id="section-name" class="menu-section">
    <div class="container">
        <h2 class="section-title">Section Title</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <img src="images/produkt1.jpg" alt="Product Name">
                <h3>Product Name</h3>
                <p>Short description</p>
                <span class="price">129 kr</span>
            </div>
            <!-- More menu items -->
        </div>
    </div>
</section>
```

### Contact & Footer
- Contact information
- Opening hours
- Social media links
- Copyright

## CSS Design Specifications

### Color Palette
- Background: #0f0f0f or #121212
- Text: #ffffff with #cccccc for secondary
- Accent: #ff6b35 (orange) or #ff4757 (red) for highlights
- Cards: #1a1a1a with subtle shadows

### Typography
- Primary font: Inter (sans-serif)
- Secondary font: Poppins (for headings)
- Font weights: 300-800 range

### Layout
- Container max-width: 1200px
- Grid system for menu items
- Flexbox for navigation and sections
- Responsive breakpoints:
  - Mobile: < 768px
  - Tablet: 768px - 1024px
  - Desktop: > 1024px

### Components
1. **Navbar**: Fixed position, dark background, hover effects
2. **Menu Cards**: Rounded corners, hover animations, image scaling
3. **Buttons**: Gradient backgrounds, hover states
4. **Sections**: Adequate padding, clear visual separation

## JavaScript Implementation Details

### Smooth Scrolling
```javascript
// Smooth scrolling for anchor links
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function(e) {
        e.preventDefault();
        const targetId = this.getAttribute('href');
        if(targetId === '#') return;
        
        const targetElement = document.querySelector(targetId);
        if(targetElement) {
            window.scrollTo({
                top: targetElement.offsetTop - 80, // Adjust for sticky header
                behavior: 'smooth'
            });
        }
    });
});
```

### Mobile Menu Toggle
```javascript
// Mobile menu functionality
const hamburger = document.querySelector('.hamburger');
const navMenu = document.querySelector('.nav-menu');

hamburger.addEventListener('click', () => {
    hamburger.classList.toggle('active');
    navMenu.classList.toggle('active');
});

// Close menu when clicking a link
document.querySelectorAll('.nav-menu a').forEach(link => {
    link.addEventListener('click', () => {
        hamburger.classList.remove('active');
        navMenu.classList.remove('active');
    });
});
```

### Optional: Active Navigation Highlight
```javascript
// Highlight active section in navigation
window.addEventListener('scroll', () => {
    const sections = document.querySelectorAll('section');
    const navLinks = document.querySelectorAll('.nav-menu a');
    
    let current = '';
    sections.forEach(section => {
        const sectionTop = section.offsetTop;
        const sectionHeight = section.clientHeight;
        if(scrollY >= (sectionTop - 100)) {
            current = section.getAttribute('id');
        }
    });
    
    navLinks.forEach(link => {
        link.classList.remove('active');
        if(link.getAttribute('href') === `#${current}`) {
            link.classList.add('active');
        }
    });
});
```

### Complete script.js File
```javascript
// Tasty Heiane Restaurant Website - JavaScript
document.addEventListener('DOMContentLoaded', function() {
    // Mobile menu toggle
    const hamburger = document.querySelector('.hamburger');
    const navMenu = document.querySelector('.nav-menu');
    
    if(hamburger && navMenu) {
        hamburger.addEventListener('click', () => {
            hamburger.classList.toggle('active');
            navMenu.classList.toggle('active');
        });
        
        // Close menu when clicking a link
        document.querySelectorAll('.nav-menu a').forEach(link => {
            link.addEventListener('click', () => {
                hamburger.classList.remove('active');
                navMenu.classList.remove('active');
            });
        });
    }
    
    // Smooth scrolling for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
            const targetId = this.getAttribute('href');
            if(targetId === '#' || targetId === '#home') {
                e.preventDefault();
                window.scrollTo({
                    top: 0,
                    behavior: 'smooth'
                });
                return;
            }
            
            if(targetId.startsWith('#')) {
                e.preventDefault();
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    const headerOffset = 80;
                    const elementPosition = targetElement.offsetTop;
                    const offsetPosition = elementPosition - headerOffset;
                    
                    window.scrollTo({
                        top: offsetPosition,
                        behavior: 'smooth'
                    });
                }
            }
        });
    });
    
    // Optional: Add scroll effect to navbar
    window.addEventListener('scroll', () => {
        const navbar = document.querySelector('.navbar');
        if(window.scrollY > 50) {
            navbar.classList.add('scrolled');
        } else {
            navbar.classList.remove('scrolled');
        }
    });
});
```

## Implementation Steps

### Phase 1: Foundation
1. Create basic HTML structure with all sections
2. Set up CSS variables for colors and typography
3. Implement sticky navigation
4. Create hero section with background

### Phase 2: Menu Implementation
1. Create 8 menu sections with proper IDs
2. Implement card-based layout for menu items
3. Add placeholder images and sample content
4. Style menu items according to design

### Phase 3: Responsive Design
1. Implement mobile-first CSS
2. Create hamburger menu for mobile
3. Adjust grid layouts for different screen sizes
4. Test on various viewports

### Phase 4: Polish & Features
1. Add smooth scrolling
2. Implement hover effects and animations
3. Add contact section and footer
4. Optimize images and performance

### Phase 5: Testing
1. Cross-browser testing
2. Mobile responsiveness check
3. Performance optimization
4. Accessibility review

## Sample Menu Content Structure
Based on typical restaurant menus, here's sample content for each category:

### Rulle Meny
- Kyllingrulle: 129 kr
- Biffrulle: 149 kr
- Vegetarrulle: 119 kr
- Laksrulle: 159 kr

### Pita Meny
- Kyllingpita: 119 kr
- Kebabpita: 129 kr
- Falafelpita: 109 kr

### Tallerken Meny
- Kyllingtallerken: 169 kr
- Bifftallerken: 189 kr
- Vegetartallerken: 149 kr

### Finger Mat Meny
- Chicken Wings: 139 kr
- Mozzarella sticks: 99 kr
- Onion Rings: 89 kr

### Pizza Meny
- Margherita: 149 kr
- Pepperoni: 169 kr
- Hawaii: 159 kr

### Drikke Meny
- Coca-Cola: 39 kr
- Juice: 45 kr
- Øl: 89 kr

### Burger Meny
- Cheeseburger: 149 kr
- Baconburger: 169 kr
- Vegetarburger: 139 kr

### Ekstra Meny
- Pommes frites: 49 kr
- Salat: 59 kr
- Dipsaus: 29 kr

## Detailed CSS Architecture

### CSS Variables (Custom Properties)
```css
:root {
    --primary-bg: #0f0f0f;
    --secondary-bg: #1a1a1a;
    --card-bg: #1e1e1e;
    --text-primary: #ffffff;
    --text-secondary: #cccccc;
    --accent-color: #ff6b35;
    --accent-hover: #ff8b5c;
    --border-color: #333333;
    --shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
    --transition: all 0.3s ease;
}
```

### Component Styles

#### Navigation
- Fixed position with z-index: 1000
- Background with slight transparency
- Hover effects on menu items
- Mobile: transform menu to hamburger

#### Menu Cards
- Grid layout: 3 columns on desktop, 2 on tablet, 1 on mobile
- Card hover: scale transform and shadow enhancement
- Image: object-fit cover, fixed height
- Price: highlighted with accent color

#### Hero Section
- Full viewport height with background image
- Overlay for text readability
- Centered content with animation

#### Responsive Breakpoints
```css
/* Mobile First */
.container { width: 100%; padding: 0 20px; }

/* Tablet */
@media (min-width: 768px) {
    .container { max-width: 720px; }
    .menu-grid { grid-template-columns: repeat(2, 1fr); }
}

/* Desktop */
@media (min-width: 1024px) {
    .container { max-width: 1200px; }
    .menu-grid { grid-template-columns: repeat(3, 1fr); }
    .nav-menu { display: flex; }
}

/* Mobile Menu Styles */
.hamburger {
    display: none;
    cursor: pointer;
    flex-direction: column;
    justify-content: space-between;
    width: 30px;
    height: 21px;
}

.hamburger .bar {
    height: 3px;
    width: 100%;
    background-color: var(--text-primary);
    border-radius: 10px;
    transition: var(--transition);
}

@media (max-width: 1023px) {
    .hamburger {
        display: flex;
    }
    
    .nav-menu {
        position: fixed;
        left: -100%;
        top: 70px;
        flex-direction: column;
        background-color: var(--primary-bg);
        width: 100%;
        text-align: center;
        transition: 0.3s;
        box-shadow: var(--shadow);
        padding: 20px 0;
        z-index: 999;
    }
    
    .nav-menu.active {
        left: 0;
    }
    
    .nav-menu li {
        margin: 15px 0;
    }
    
    .hamburger.active .bar:nth-child(2) {
        opacity: 0;
    }
    
    .hamburger.active .bar:nth-child(1) {
        transform: translateY(9px) rotate(45deg);
    }
    
    .hamburger.active .bar:nth-child(3) {
        transform: translateY(-9px) rotate(-45deg);
    }
}

/* Responsive Typography */
@media (max-width: 768px) {
    h1 { font-size: 2.5rem; }
    h2 { font-size: 2rem; }
    h3 { font-size: 1.5rem; }
    .hero-content p { font-size: 1.2rem; }
}

/* Responsive Hero Section */
@media (max-width: 768px) {
    .hero {
        height: 70vh;
        background-position: center;
    }
    
    .hero-content {
        padding: 0 20px;
    }
}

/* Responsive Contact Section */
@media (max-width: 768px) {
    .contact-info {
        flex-direction: column;
        gap: 30px;
    }
    
    .contact-item {
        width: 100%;
    }
}
```

## Complete Menu Sections HTML Structure

```html
<!-- Rulle Meny Section -->
<section id="rulle" class="menu-section">
    <div class="container">
        <h2 class="section-title">Rulle meny</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <img src="images/rulle1.jpg" alt="Kyllingrulle">
                <h3>Kyllingrulle</h3>
                <p>Fylt med kylling, salat, dressing og frisk grønnsaker</p>
                <span class="price">129 kr</span>
            </div>
            <div class="menu-item">
                <img src="images/rulle2.jpg" alt="Biffrulle">
                <h3>Biffrulle</h3>
                <p>Mør biff, paprika, løk og spesial saus</p>
                <span class="price">149 kr</span>
            </div>
            <!-- Add more items as needed -->
        </div>
    </div>
</section>

<!-- Pita Meny Section -->
<section id="pita" class="menu-section">
    <div class="container">
        <h2 class="section-title">Pita meny</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <img src="images/pita1.jpg" alt="Kyllingpita">
                <h3>Kyllingpita</h3>
                <p>Fylt med grillet kylling, salat og dressing</p>
                <span class="price">119 kr</span>
            </div>
            <!-- Add more items -->
        </div>
    </div>
</section>

<!-- Tallerken Meny Section -->
<section id="tallerken" class="menu-section">
    <div class="container">
        <h2 class="section-title">Tallerken meny</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <img src="images/tallerken1.jpg" alt="Kyllingtallerken">
                <h3>Kyllingtallerken</h3>
                <p>Grillet kylling med ris, salat og dip</p>
                <span class="price">169 kr</span>
            </div>
            <!-- Add more items -->
        </div>
    </div>
</section>

<!-- Finger Mat Meny Section -->
<section id="finger" class="menu-section">
    <div class="container">
        <h2 class="section-title">Finger mat meny</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <img src="images/finger1.jpg" alt="Chicken Wings">
                <h3>Chicken Wings</h3>
                <p>Krydrede kyllingvinger med dip</p>
                <span class="price">139 kr</span>
            </div>
            <!-- Add more items -->
        </div>
    </div>
</section>

<!-- Pizza Meny Section -->
<section id="pizza" class="menu-section">
    <div class="container">
        <h2 class="section-title">Pizza meny</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <img src="images/pizza1.jpg" alt="Margherita">
                <h3>Margherita</h3>
                <p>Klassisk pizza med tomatsaus og mozzarella</p>
                <span class="price">149 kr</span>
            </div>
            <!-- Add more items -->
        </div>
    </div>
</section>

<!-- Drikke Meny Section -->
<section id="drikke" class="menu-section">
    <div class="container">
        <h2 class="section-title">Drikke meny</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <img src="images/drikke1.jpg" alt="Coca-Cola">
                <h3>Coca-Cola</h3>
                <p>33cl boks</p>
                <span class="price">39 kr</span>
            </div>
            <!-- Add more items -->
        </div>
    </div>
</section>

<!-- Burger Meny Section -->
<section id="burger" class="menu-section">
    <div class="container">
        <h2 class="section-title">Burger meny</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <img src="images/burger1.jpg" alt="Cheeseburger">
                <h3>Cheeseburger</h3>
                <p>Biffburger med cheddar, salat og dressing</p>
                <span class="price">149 kr</span>
            </div>
            <!-- Add more items -->
        </div>
    </div>
</section>

<!-- Ekstra Meny Section -->
<section id="ekstra" class="menu-section">
    <div class="container">
        <h2 class="section-title">Ekstra meny</h2>
        <div class="menu-grid">
            <div class="menu-item">
                <img src="images/ekstra1.jpg" alt="Pommes frites">
                <h3>Pommes frites</h3>
                <p>Krispige pommes frites</p>
                <span class="price">49 kr</span>
            </div>
            <!-- Add more items -->
        </div>
    </div>
</section>
```

## Website Architecture Diagram

```mermaid
graph TB
    A[Website] --> B[HTML Structure]
    A --> C[CSS Styling]
    A --> D[JavaScript Features]
    
    B --> B1[Navigation]
    B --> B2[Hero Section]
    B --> B3[Menu Sections]
    B --> B4[Contact & Footer]
    
    B3 --> B3a[Rulle Meny]
    B3 --> B3b[Pita Meny]
    B3 --> B3c[Tallerken Meny]
    B3 --> B3d[Finger Mat]
    B3 --> B3e[Pizza Meny]
    B3 --> B3f[Drikke Meny]
    B3 --> B3g[Burger Meny]
    B3 --> B3h[Ekstra Meny]
    
    C --> C1[Dark Theme]
    C --> C2[Responsive Design]
    C --> C3[Card Layout]
    C --> C4[Typography]
    
    D --> D1[Mobile Menu Toggle]
    D --> D2[Smooth Scrolling]
    D --> D3[Optional Lazy Loading]
    
    B3a --> B3a1[Menu Item Cards]
    B3a1 --> B3a1a[Image]
    B3a1 --> B3a1b[Title]
    B3a1 --> B3a1c[Description]
    B3a1 --> B3a1d[Price]
```

## Implementation Checklist

### HTML Files
- [ ] index.html with complete structure
- [ ] Proper semantic HTML tags
- [ ] Accessibility attributes (aria-labels, alt text)
- [ ] Meta tags for SEO

### CSS Files
- [ ] style.css with all component styles
- [ ] CSS variables for theming
- [ ] Responsive breakpoints
- [ ] Animation and transition effects
- [ ] Cross-browser compatibility

### JavaScript Files
- [ ] script.js with mobile menu toggle
- [ ] Smooth scrolling implementation
- [ ] Optional: Form validation for contact

### Assets
- [ ] images/ directory with placeholder images
- [ ] Optimized images for web
- [ ] Favicon and logo files

## Testing Plan

### Functional Testing
- [ ] Navigation links work correctly
- [ ] Mobile menu opens/closes
- [ ] Smooth scrolling between sections
- [ ] All images load properly

### Responsive Testing
- [ ] Desktop (1920px, 1440px, 1366px)
- [ ] Tablet (1024px, 768px)
- [ ] Mobile (480px, 375px, 320px)
- [ ] Landscape orientation

### Performance Testing
- [ ] Page load time < 3 seconds
- [ ] Image optimization
- [ ] Minified CSS/JS (if needed)
- [ ] Lighthouse score > 90

### Accessibility Testing
- [ ] Screen reader compatibility
- [ ] Keyboard navigation
- [ ] Color contrast ratio
- [ ] Semantic HTML structure

## Deployment Options

### Option 1: Local Development
1. Open index.html in browser
2. Use Live Server extension in VSCode for auto-reload
3. Test with different screen sizes using browser dev tools

### Option 2: GitHub Pages
1. Create GitHub repository
2. Push all files to main branch
3. Enable GitHub Pages in repository settings
4. Website will be available at https://username.github.io/repository

### Option 3: Netlify/Vercel
1. Drag and drop project folder to Netlify
2. Connect GitHub repository for continuous deployment
3. Custom domain configuration (optional)

## Maintenance and Updates

### Adding New Menu Items
1. Add new `.menu-item` div to appropriate section
2. Update image path in `src="images/..."`
3. Update text content (name, description, price)
4. Ensure image exists in images/ folder

### Changing Design
1. Modify CSS variables in `:root` for theme colors
2. Update breakpoints in media queries for responsive adjustments
3. Modify component styles in respective CSS sections

### Adding New Sections
1. Add new `<section>` with unique ID
2. Add navigation link to navbar
3. Style section in CSS
4. Update smooth scrolling JavaScript if needed

## Final Review Checklist

### HTML
- [ ] Valid HTML5 doctype
- [ ] Proper semantic structure
- [ ] Alt attributes for all images
- [ ] ARIA labels where needed
- [ ] Responsive meta tag
- [ ] Favicon link

### CSS
- [ ] CSS variables for theming
- [ ] Responsive design implemented
- [ ] Cross-browser compatibility
- [ ] Performance optimized (no unused styles)
- [ ] Accessibility considerations

### JavaScript
- [ ] Mobile menu works correctly
- [ ] Smooth scrolling functional
- [ ] No JavaScript errors in console
- [ ] Graceful degradation if JS disabled

### Performance
- [ ] Images optimized for web
- [ ] CSS and JS minified (if needed)
- [ ] Fast loading times
- [ ] Lighthouse score > 90

## Next Steps
1. Switch to Code mode to implement the HTML and CSS
2. Create placeholder images for products
3. Test the implementation
4. Deploy or share the final website

## Notes
- The actual menu data should be extracted from the provided URL
- Images should be optimized for web (compressed, proper dimensions)
- Consider adding a booking system or online ordering if needed in future
- Ensure WCAG accessibility standards are met
- The design is inspired by teasty.no but adapted for Tasty Heiane brand