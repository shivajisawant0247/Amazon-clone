# Amazon Clone

A responsive Amazon homepage clone built with HTML and CSS.

## Features

- **Navigation Bar** - Amazon-style navbar with logo, address selector, search bar, account links, and cart
- **Hero Section** - Hero banner with promotional message
- **Product Categories** - 12 product category boxes with hover effects (Fruits, Vegetables, Dairy, Beverages, Electronics, Fashion, Home Decor, Beauty, Kitchen, Toys, Books, Pet Supplies)
- **Footer** - Multi-column footer with links, copyright, and back-to-top button
- **Responsive Design** - Mobile-responsive layout with breakpoints at 850px and 600px

## Tech Stack

- **HTML5** - Semantic HTML structure
- **CSS3** - Flexbox, Flex-wrap, CSS Grid, Flexbox, Media Queries
- **Font Awesome** - Icons (Cart, Location, Search, Cart)

## Project Structure

```
Amazon-clone/
├── index.html      # Main HTML file
├── styles.css      # Stylesheet
├── amazonlogo.png  # Amazon logo
└── amzonhero.jpg   # Hero banner image
```

## Features Implemented

### Navigation Bar
- Amazon logo with hover effect
- Delivery address selector (India)
- Search bar with focus glow effect
- Account & Lists, Returns & Orders, Help & Contact links
- Shopping cart with item counter

### Shop Section
- 12 product category boxes in responsive grid
- Hover effects on product links
- Background images from Unsplash

### Footer
- Back to top button
- 4-column footer links
- Amazon logo
- Legal links and copyright

### Responsive Breakpoints
- **≤850px**: 2-column product grid, stacked footer
- **≤600px**: Stacked navbar, single-column products

## Getting Started

1. Clone the repository
2. Open `index.html` in a browser

```bash
# Or serve locally
npx serve .
# or
python -m http.server
```

## External Dependencies

- [Font Awesome 6](https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css) - Icons
- [Unsplash](https://unsplash.com) - Product category images
- [pngimg.com](https://pngimg.com) - Amazon logo

## License

Educational project - Amazon clone for learning purposes.