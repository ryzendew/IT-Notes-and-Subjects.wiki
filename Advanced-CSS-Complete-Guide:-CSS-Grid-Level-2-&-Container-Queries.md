# Advanced CSS Complete Guide: CSS Grid Level 2 & Container Queries

## Table of Contents
- [Introduction to Advanced CSS](#introduction-to-advanced-css)
- [CSS Grid Level 2](#css-grid-level-2)
  - [Subgrid](#subgrid)
  - [Masonry Layout](#masonry-layout)
  - [Grid Level 2 Properties](#grid-level-2-properties)
- [Container Queries](#container-queries)
  - [Container Query Basics](#container-query-basics)
  - [Container Query Units](#container-query-units)
  - [Container Query Syntax](#container-query-syntax)
- [Advanced Layout Patterns](#advanced-layout-patterns)
- [Real-World Examples](#real-world-examples)
- [Browser Support & Fallbacks](#browser-support--fallbacks)
- [Best Practices](#best-practices)

## Introduction to Advanced CSS

### What's New in Advanced CSS?
Modern CSS introduces powerful layout capabilities that go beyond traditional responsive design:
- **CSS Grid Level 2**: Subgrid and masonry layouts
- **Container Queries**: Component-based responsive design
- **New CSS Units**: Container-relative units (cqw, cqh, cqi, cqb)
- **Advanced Selectors**: :has(), :is(), :where()

### Why These Features Matter
- **True Component Isolation**: Components that adapt to their containers, not just viewport
- **Nested Layout Control**: Perfect alignment in complex grid systems
- **Reduced JavaScript Dependency**: Complex layouts without JS
- **Better Maintainability**: More semantic, readable CSS

## CSS Grid Level 2

### Subgrid

#### What is Subgrid?
Subgrid allows grid items to inherit the grid tracks of their parent grid, creating perfectly aligned nested grids.

#### Basic Subgrid Example
```css
/* Parent grid */
.grid-container {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
  grid-template-rows: auto 1fr auto;
  gap: 20px;
  padding: 20px;
  border: 2px solid #333;
}

/* Child grid using subgrid */
.grid-item {
  grid-column: 1 / -1; /* Span all columns */
  display: grid;
  grid-template-columns: subgrid; /* Inherit parent's columns */
  grid-template-rows: subgrid; /* Inherit parent's rows */
  gap: inherit; /* Inherit gap */
  align-items: center;
}

/* Individual items in subgrid */
.sub-item {
  padding: 10px;
  background: #f0f0f0;
  border: 1px solid #ccc;
}
```

```html
<div class="grid-container">
  <header>Header</header>
  
  <div class="grid-item">
    <div class="sub-item">Subitem 1</div>
    <div class="sub-item">Subitem 2</div>
    <div class="sub-item">Subitem 3</div>
  </div>
  
  <footer>Footer</footer>
</div>
```

#### Advanced Subgrid Patterns

##### Card Layout with Subgrid
```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  padding: 2rem;
}

.card {
  display: grid;
  grid-template-rows: subgrid;
  grid-row: span 3; /* Card spans 3 rows in parent */
  gap: 1rem;
  padding: 1.5rem;
  border: 1px solid #e1e5e9;
  border-radius: 12px;
  background: white;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.card-header {
  font-size: 1.25rem;
  font-weight: 600;
  color: #1a1a1a;
}

.card-content {
  line-height: 1.6;
  color: #666;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  border-top: 1px solid #f0f0f0;
}
```

```html
<div class="card-grid">
  <article class="card">
    <h3 class="card-header">Card Title 1</h3>
    <div class="card-content">
      <p>This card content aligns perfectly with other cards because of subgrid.</p>
    </div>
    <footer class="card-footer">
      <button>Action</button>
      <span>Meta</span>
    </footer>
  </article>
  
  <article class="card">
    <h3 class="card-header">Card Title 2 with Longer Heading</h3>
    <div class="card-content">
      <p>This card has more content but still maintains perfect alignment with other cards thanks to subgrid.</p>
      <p>Additional paragraph to demonstrate consistent spacing.</p>
    </div>
    <footer class="card-footer">
      <button>Action</button>
      <span>Meta Info</span>
    </footer>
  </article>
</div>
```

##### Form Layout with Subgrid
```css
.form-grid {
  display: grid;
  grid-template-columns: [label] auto [input] 1fr [actions] auto;
  grid-template-rows: auto;
  gap: 1.5rem;
  max-width: 600px;
  margin: 0 auto;
  padding: 2rem;
}

.form-section {
  display: grid;
  grid-template-columns: subgrid;
  grid-column: 1 / -1;
  gap: inherit;
  padding: 1rem 0;
  border-bottom: 1px solid #eee;
}

.form-label {
  grid-column: label;
  align-self: center;
  font-weight: 500;
  color: #333;
}

.form-input {
  grid-column: input;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 1rem;
}

.form-actions {
  grid-column: actions;
  display: flex;
  gap: 0.5rem;
  align-self: center;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .form-grid {
    grid-template-columns: 1fr;
    grid-template-rows: auto;
  }
  
  .form-section {
    grid-template-columns: 1fr;
    grid-template-rows: subgrid;
    grid-row: span 3;
  }
  
  .form-label {
    grid-column: 1;
    grid-row: 1;
  }
  
  .form-input {
    grid-column: 1;
    grid-row: 2;
  }
  
  .form-actions {
    grid-column: 1;
    grid-row: 3;
    justify-content: flex-start;
  }
}
```

```html
<form class="form-grid">
  <div class="form-section">
    <label class="form-label" for="name">Full Name</label>
    <input class="form-input" type="text" id="name" required>
    <div class="form-actions">
      <button type="button">Clear</button>
    </div>
  </div>
  
  <div class="form-section">
    <label class="form-label" for="email">Email Address</label>
    <input class="form-input" type="email" id="email" required>
    <div class="form-actions">
      <button type="button">Verify</button>
    </div>
  </div>
  
  <div class="form-section">
    <label class="form-label" for="message">Message</label>
    <textarea class="form-input" id="message" rows="4" required></textarea>
    <div class="form-actions">
      <button type="button">Format</button>
    </div>
  </div>
</form>
```

### Masonry Layout

#### What is Masonry Layout?
Masonry layout positions items optimally based on available vertical space, similar to Pinterest's layout.

#### Basic Masonry Example
```css
.masonry-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  grid-template-rows: masonry; /* This enables masonry layout */
  gap: 1.5rem;
  padding: 2rem;
}

.masonry-item {
  break-inside: avoid; /* Prevent items from breaking across columns */
  padding: 1.5rem;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  border: 1px solid #e1e5e9;
}

/* Different content heights for demonstration */
.masonry-item:nth-child(3n) {
  min-height: 200px;
}

.masonry-item:nth-child(3n + 1) {
  min-height: 150px;
}

.masonry-item:nth-child(3n + 2) {
  min-height: 250px;
}
```

```html
<div class="masonry-grid">
  <div class="masonry-item">
    <h3>Short Content</h3>
    <p>This item has minimal content.</p>
  </div>
  
  <div class="masonry-item">
    <h3>Medium Content</h3>
    <p>This item has more content that will make it taller than the first item.</p>
    <p>Additional paragraph to increase height.</p>
  </div>
  
  <div class="masonry-item">
    <h3>Tall Content</h3>
    <p>This item has significantly more content.</p>
    <p>Multiple paragraphs to demonstrate the masonry effect.</p>
    <p>The layout will automatically optimize vertical space.</p>
    <p>No JavaScript required!</p>
  </div>
  
  <div class="masonry-item">
    <h3>Another Short One</h3>
    <p>Back to shorter content.</p>
  </div>
</div>
```

#### Advanced Masonry with Images
```css
.photo-masonry {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  grid-template-rows: masonry;
  gap: 1rem;
  padding: 1rem;
}

.photo-item {
  break-inside: avoid;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.photo-item:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.2);
}

.photo-item img {
  width: 100%;
  height: auto;
  display: block;
  object-fit: cover;
}

/* Different aspect ratios for realistic masonry */
.photo-item:nth-child(5n) img { aspect-ratio: 1 / 1; }
.photo-item:nth-child(5n + 1) img { aspect-ratio: 4 / 3; }
.photo-item:nth-child(5n + 2) img { aspect-ratio: 3 / 4; }
.photo-item:nth-child(5n + 3) img { aspect-ratio: 16 / 9; }
.photo-item:nth-child(5n + 4) img { aspect-ratio: 9 / 16; }
```

```html
<div class="photo-masonry">
  <div class="photo-item">
    <img src="landscape1.jpg" alt="Landscape photo">
  </div>
  <div class="photo-item">
    <img src="portrait1.jpg" alt="Portrait photo">
  </div>
  <div class="photo-item">
    <img src="square1.jpg" alt="Square photo">
  </div>
  <div class="photo-item">
    <img src="landscape2.jpg" alt="Landscape photo">
  </div>
  <div class="photo-item">
    <img src="portrait2.jpg" alt="Portrait photo">
  </div>
</div>
```

### Grid Level 2 Properties

#### New Grid Properties
```css
.advanced-grid {
  display: grid;
  
  /* Grid Level 2 Properties */
  grid-template-columns: [main-start] 1fr [content-start] 2fr [content-end] 1fr [main-end];
  grid-template-rows: [header-start] auto [header-end content-start] 1fr [content-end footer-start] auto [footer-end];
  
  /* Subgrid support */
  subgrid: [row-line-1] [row-line-2] [row-line-3] / [col-line-1] [col-line-2] [col-line-3];
  
  /* Masonry layout */
  grid-template-rows: masonry;
  align-tracks: stretch; /* or start, end, center, stretch */
  justify-tracks: start; /* or end, center, stretch */
  
  /* Gap improvements */
  gap: 20px;
  row-gap: 15px;
  column-gap: 25px;
}

/* Grid-relative positioning */
.grid-item-advanced {
  grid-column: content-start / content-end;
  grid-row: header-end / footer-start;
  
  /* Spanning with line names */
  grid-column: col-line-1 / span 2;
  grid-row: row-line-2 / span 2;
}
```

## Container Queries

### Container Query Basics

#### What are Container Queries?
Container queries allow elements to style themselves based on the size of their container rather than the viewport.

#### Basic Container Query Setup
```css
/* Step 1: Define a container */
.card-container {
  container-type: inline-size;
  container-name: card-container;
  /* or shorthand: container: card-container / inline-size; */
}

/* Step 2: Query the container */
@container card-container (min-width: 400px) {
  .card {
    display: flex;
    gap: 1rem;
  }
  
  .card-image {
    width: 150px;
    height: 150px;
  }
}

@container card-container (min-width: 600px) {
  .card {
    flex-direction: column;
    text-align: center;
  }
  
  .card-image {
    width: 100%;
    height: 200px;
  }
}

/* Default styles (mobile first) */
.card {
  padding: 1rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: white;
}

.card-image {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 4px;
}
```

```html
<div class="card-container" style="width: 100%; max-width: 800px; margin: 0 auto;">
  <div class="card">
    <img class="card-image" src="image.jpg" alt="Example image">
    <div class="card-content">
      <h3>Card Title</h3>
      <p>This card adapts based on its container width, not the viewport!</p>
    </div>
  </div>
</div>
```

### Container Query Units

#### New Container-Relative Units
```css
.component {
  container-type: inline-size;
  container-name: component;
}

.component-content {
  /* Container Query Units */
  padding: 5cqw; /* 5% of container width */
  margin: 2cqh; /* 2% of container height */
  font-size: clamp(1rem, 3cqi, 2rem); /* 3% of container inline size */
  max-width: 80cqb; /* 80% of container block size */
  
  /* Min/Max container units */
  min-height: 50cqmin; /* 50% of smaller dimension */
  max-width: 90cqmax; /* 90% of larger dimension */
}

@container component (min-width: 300px) {
  .component-content {
    padding: 10cqw;
    font-size: clamp(1.25rem, 4cqi, 2.5rem);
  }
}
```

#### Practical Container Unit Examples
```css
.responsive-component {
  container-type: inline-size;
  container-name: responsive-comp;
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
}

.responsive-content {
  /* Responsive padding based on container */
  padding: 5cqw;
  
  /* Responsive typography */
  font-size: clamp(1rem, 2cqi, 1.5rem);
  line-height: clamp(1.4, 4cqi, 1.8);
  
  /* Responsive spacing */
  gap: 5cqw;
}

@container responsive-comp (min-width: 500px) {
  .responsive-content {
    padding: 10cqw 5cqw;
    font-size: clamp(1.25rem, 3cqi, 2rem);
  }
}

@container responsive-comp (min-width: 800px) {
  .responsive-content {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: 10cqw;
  }
}
```

### Container Query Syntax

#### Multiple Container Queries
```css
.component {
  container-type: inline-size;
  container-name: main-component;
}

/* Single condition */
@container main-component (min-width: 400px) {
  .component-content { display: flex; }
}

/* Multiple conditions */
@container main-component (min-width: 600px) and (max-width: 900px) {
  .component-content { flex-direction: column; }
}

/* Using container() function */
@container style(--theme: dark) {
  .component-content { background: #333; color: white; }
}

/* Complex queries */
@container main-component (min-width: 800px) and (aspect-ratio > 1) {
  .component-content { 
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
  }
}
```

#### Container Query Fallbacks
```css
/* Modern container queries */
@container (min-width: 400px) {
  .modern-component {
    /* Modern styles */
  }
}

/* Fallback for older browsers */
@supports not (container-type: inline-size) {
  .modern-component {
    /* Fallback using media queries */
    @media (min-width: 768px) {
      /* Similar responsive behavior */
    }
  }
}
```

## Advanced Layout Patterns

### Component-Driven Dashboard
```css
/* Dashboard with container queries */
.dashboard {
  display: grid;
  grid-template-columns: 250px 1fr;
  grid-template-rows: auto 1fr;
  gap: 1rem;
  padding: 1rem;
  min-height: 100vh;
}

.sidebar {
  grid-column: 1;
  grid-row: 1 / -1;
}

.main-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1rem;
  grid-column: 2;
  grid-row: 2;
}

/* Widget containers */
.widget {
  container-type: inline-size;
  container-name: widget;
  padding: 1rem;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

/* Widget adaptations based on container size */
@container widget (min-width: 300px) {
  .widget-content {
    display: grid;
    grid-template-columns: auto 1fr;
    gap: 1rem;
    align-items: center;
  }
  
  .widget-chart {
    height: 120px;
  }
}

@container widget (min-width: 500px) {
  .widget-content {
    grid-template-columns: 1fr;
    text-align: center;
  }
  
  .widget-chart {
    height: 200px;
  }
  
  .widget-stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
  }
}
```

### Advanced Card System
```css
/* Card system with subgrid and container queries */
.cards-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  grid-template-rows: masonry;
  gap: 2rem;
  padding: 2rem;
}

.card-v2 {
  container-type: inline-size;
  container-name: card;
  display: grid;
  grid-template-rows: subgrid;
  grid-row: span 4;
  gap: 1rem;
  padding: 1.5rem;
  background: white;
  border: 1px solid #e1e5e9;
  border-radius: 12px;
  transition: all 0.3s ease;
}

.card-v2:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.12);
}

/* Container query adaptations */
@container card (min-width: 350px) {
  .card-v2 {
    grid-template-columns: auto 1fr;
    grid-template-rows: subgrid;
    grid-row: span 3;
  }
  
  .card-image {
    grid-column: 1;
    grid-row: 1 / -1;
    width: 80px;
    height: 80px;
  }
  
  .card-content {
    grid-column: 2;
  }
}

@container card (min-width: 500px) {
  .card-v2 {
    grid-template-columns: 1fr;
    grid-template-rows: subgrid;
    grid-row: span 4;
    text-align: center;
  }
  
  .card-image {
    grid-column: 1;
    grid-row: 1;
    width: 100%;
    height: 200px;
    margin: 0 auto;
  }
  
  .card-content {
    grid-column: 1;
  }
}

/* Card elements */
.card-image {
  width: 100%;
  height: 160px;
  object-fit: cover;
  border-radius: 8px;
}

.card-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: #1a1a1a;
  margin: 0 0 0.5rem 0;
}

.card-description {
  color: #666;
  line-height: 1.5;
  margin: 0 0 1rem 0;
}

.card-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  border-top: 1px solid #f0f0f0;
  font-size: 0.875rem;
  color: #888;
}
```

## Real-World Examples

### E-commerce Product Grid
```css
/* Product grid with advanced features */
.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  grid-template-rows: masonry;
  gap: 2rem;
  padding: 2rem;
}

.product-card {
  container-type: inline-size;
  container-name: product;
  display: grid;
  grid-template-rows: subgrid;
  grid-row: span 5;
  gap: 1rem;
  padding: 1.5rem;
  background: white;
  border: 1px solid #e1e5e9;
  border-radius: 12px;
  transition: all 0.3s ease;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 32px rgba(0,0,0,0.15);
}

/* Product card adaptations */
@container product (min-width: 300px) {
  .product-card {
    grid-template-columns: 1fr auto;
    grid-template-rows: subgrid;
    grid-row: span 4;
  }
  
  .product-image {
    grid-column: 1 / -1;
    grid-row: 1;
  }
  
  .product-info {
    grid-column: 1;
    grid-row: 2;
  }
  
  .product-price {
    grid-column: 2;
    grid-row: 2;
    align-self: start;
  }
  
  .product-actions {
    grid-column: 1 / -1;
    grid-row: 3;
  }
}

@container product (min-width: 400px) {
  .product-card {
    grid-template-columns: 120px 1fr auto;
    grid-template-rows: subgrid;
    grid-row: span 3;
  }
  
  .product-image {
    grid-column: 1;
    grid-row: 1 / -1;
    width: 120px;
    height: 120px;
  }
  
  .product-info {
    grid-column: 2;
    grid-row: 1;
  }
  
  .product-price {
    grid-column: 3;
    grid-row: 1;
  }
  
  .product-actions {
    grid-column: 2 / -1;
    grid-row: 2;
  }
}

/* Product elements */
.product-image {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 8px;
}

.product-title {
  font-size: 1.125rem;
  font-weight: 600;
  color: #1a1a1a;
  margin: 0 0 0.5rem 0;
  line-height: 1.3;
}

.product-description {
  color: #666;
  font-size: 0.875rem;
  line-height: 1.4;
  margin: 0;
}

.product-price {
  font-size: 1.25rem;
  font-weight: 700;
  color: #2ecc71;
}

.product-actions {
  display: flex;
  gap: 0.5rem;
}

.btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-primary {
  background: #3498db;
  color: white;
}

.btn-primary:hover {
  background: #2980b9;
}

.btn-secondary {
  background: #ecf0f1;
  color: #2c3e50;
}

.btn-secondary:hover {
  background: #bdc3c7;
}
```

```html
<div class="products-grid">
  <div class="product-card">
    <img class="product-image" src="product1.jpg" alt="Product 1">
    <div class="product-info">
      <h3 class="product-title">Wireless Bluetooth Headphones</h3>
      <p class="product-description">High-quality sound with noise cancellation</p>
    </div>
    <div class="product-price">$129.99</div>
    <div class="product-actions">
      <button class="btn btn-primary">Add to Cart</button>
      <button class="btn btn-secondary">Wishlist</button>
    </div>
  </div>
  
  <div class="product-card">
    <img class="product-image" src="product2.jpg" alt="Product 2">
    <div class="product-info">
      <h3 class="product-title">Smart Fitness Watch with Heart Rate Monitor</h3>
      <p class="product-description">Track your workouts and health metrics with this advanced smartwatch featuring GPS and long battery life.</p>
    </div>
    <div class="product-price">$199.99</div>
    <div class="product-actions">
      <button class="btn btn-primary">Add to Cart</button>
      <button class="btn btn-secondary">Wishlist</button>
    </div>
  </div>
</div>
```

### Advanced Navigation System
```css
/* Navigation with container queries */
.nav-container {
  container-type: inline-size;
  container-name: navigation;
  width: 100%;
  background: #2c3e50;
  color: white;
}

.navigation {
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 2rem;
  padding: 1rem 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

/* Navigation adaptations */
@container navigation (max-width: 768px) {
  .navigation {
    grid-template-columns: auto 1fr;
    gap: 1rem;
  }
  
  .nav-links {
    display: none;
  }
  
  .mobile-menu-btn {
    display: block;
  }
}

@container navigation (min-width: 769px) {
  .nav-links {
    display: flex;
    gap: 2rem;
  }
  
  .mobile-menu-btn {
    display: none;
  }
}

@container navigation (min-width: 1024px) {
  .navigation {
    grid-template-columns: auto 1fr auto auto;
  }
  
  .nav-cta {
    display: block;
  }
}

/* Navigation elements */
.logo {
  font-size: 1.5rem;
  font-weight: 700;
  color: #3498db;
}

.nav-links {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  gap: 2rem;
}

.nav-links a {
  color: white;
  text-decoration: none;
  transition: color 0.3s ease;
}

.nav-links a:hover {
  color: #3498db;
}

.nav-cta {
  background: #e74c3c;
  color: white;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s ease;
}

.nav-cta:hover {
  background: #c0392b;
}

.mobile-menu-btn {
  background: none;
  border: none;
  color: white;
  font-size: 1.5rem;
  cursor: pointer;
}
```

## Browser Support & Fallbacks

### Feature Detection
```css
/* Feature detection for container queries */
@supports (container-type: inline-size) {
  .modern-component {
    container-type: inline-size;
  }
  
  @container (min-width: 400px) {
    .modern-component {
      /* Container query styles */
    }
  }
}

@supports not (container-type: inline-size) {
  .modern-component {
    /* Fallback using media queries */
    @media (min-width: 768px) {
      /* Similar responsive behavior */
    }
  }
}

/* Feature detection for subgrid */
@supports (grid-template-columns: subgrid) {
  .advanced-grid {
    grid-template-columns: subgrid;
  }
}

@supports not (grid-template-columns: subgrid) {
  .advanced-grid {
    /* Fallback grid */
    grid-template-columns: 1fr 1fr 1fr;
  }
}
```

### Progressive Enhancement Strategy
```css
/* Base styles (works everywhere) */
.component {
  display: block;
  padding: 1rem;
  background: white;
  border: 1px solid #ddd;
}

/* Enhanced styles with container queries */
@supports (container-type: inline-size) {
  .component {
    container-type: inline-size;
    container-name: component;
  }
  
  @container component (min-width: 400px) {
    .component {
      display: flex;
      gap: 1rem;
    }
  }
}

/* Fallback for older browsers */
@supports not (container-type: inline-size) {
  @media (min-width: 768px) {
    .component {
      display: flex;
      gap: 1rem;
    }
  }
}
```

### JavaScript Feature Detection
```javascript
// Check for container query support
const supportsContainerQueries = 'container' in document.documentElement.style;
const supportsSubgrid = 'subgrid' in document.documentElement.style;

// Apply fallbacks if needed
if (!supportsContainerQueries) {
  document.documentElement.classList.add('no-container-queries');
}

if (!supportsSubgrid) {
  document.documentElement.classList.add('no-subgrid');
}

// Use CSS @supports in combination
// CSS can then use: .no-container-queries .component { fallback styles }
```

## Best Practices

### 1. Container Query Strategy
```css
/* Good: Mobile-first container queries */
.component {
  /* Base mobile styles */
  container-type: inline-size;
}

@container (min-width: 400px) {
  .component { /* Tablet styles */ }
}

@container (min-width: 800px) {
  .component { /* Desktop styles */ }
}

/* Avoid: Desktop-first container queries */
.component {
  /* Base desktop styles */
  container-type: inline-size;
}

@container (max-width: 799px) {
  .component { /* Tablet styles */ }
}

@container (max-width: 399px) {
  .component { /* Mobile styles */ }
}
```

### 2. Naming Conventions
```css
/* Use semantic container names */
.card-container {
  container-type: inline-size;
  container-name: card;
}

.sidebar-widget {
  container-type: inline-size;
  container-name: widget;
}

.navigation-container {
  container-type: inline-size;
  container-name: nav;
}

/* Query with semantic names */
@container card (min-width: 400px) { /* ... */ }
@container widget (min-width: 300px) { /* ... */ }
@container nav (max-width: 768px) { /* ... */ }
```

### 3. Performance Considerations
```css
/* Good: Limit container queries */
.component {
  container-type: inline-size;
  /* Only create containers when needed */
}

/* Avoid: Container queries on many elements */
/* This can impact performance */
* {
  container-type: inline-size;
}

/* Use containment wisely */
.optimized-container {
  container-type: inline-size;
  /* Containment improves performance */
  contain: layout style size;
}
```

### 4. Maintenance Tips
```css
/* Use CSS custom properties with container queries */
:root {
  --breakpoint-sm: 400px;
  --breakpoint-md: 600px;
  --breakpoint-lg: 800px;
}

.component {
  container-type: inline-size;
}

@container (min-width: var(--breakpoint-sm)) {
  .component { /* Small breakpoint */ }
}

@container (min-width: var(--breakpoint-md)) {
  .component { /* Medium breakpoint */ }
}

@container (min-width: var(--breakpoint-lg)) {
  .component { /* Large breakpoint */ }
}

/* Document container queries */
/**
 * Container: card
 * Breakpoints:
 * - 400px: Switch to flex layout
 * - 600px: Add sidebar
 * - 800px: Full featured layout
 */
```

This comprehensive guide covers CSS Grid Level 2 and Container Queries from basic concepts to advanced real-world implementations. These modern CSS features enable truly component-driven, responsive designs that adapt to their containers rather than just the viewport, leading to more maintainable and flexible layouts.