# 📚 Food Maker API Documentation

> **Developer**: [Mallele Kranthi Kiran](https://github.com/mallele-kranthi-kiran)

This document provides comprehensive information about the Food Maker application's client-side architecture, JavaScript APIs, and integration points.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [JavaScript APIs](#javascript-apis)
- [Data Structures](#data-structures)
- [Event Handling](#event-handling)
- [Integration Points](#integration-points)
- [Configuration](#configuration)

## 🔍 Overview

Food Maker is a static web application built with vanilla JavaScript, providing a rich user experience for browsing food items, recipes, and restaurant information.

### Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Architecture**: Component-based modular design
- **Deployment**: Static hosting (GitHub Pages, Netlify)

## 🏗️ Architecture

### File Structure

```
js/
├── gallery.js         # Gallery functionality
├── item-details.js    # Item detail views
├── menu.js           # Menu interactions
├── recipe.js         # Recipe management
└── script.js         # Main application logic
```

### Module Dependencies

```mermaid
graph TD
    A[script.js] --> B[menu.js]
    A --> C[gallery.js]
    A --> D[item-details.js]
    A --> E[recipe.js]
    B --> F[Search API]
    C --> G[Image Loader]
    D --> H[Modal System]
```

## 🔧 JavaScript APIs

### Core Application API

#### `script.js` - Main Application

```javascript
// Search functionality
function searchItems(query) {
    // Searches across menu items and recipes
    // Returns: Array of matching items
}

// Navigation handler
function handleNavigation(page) {
    // Manages page transitions
    // Parameters: page (string) - target page
}

// Initialize application
function initApp() {
    // Sets up event listeners and initial state
}
```

### Menu API (`menu.js`)

```javascript
// Menu item structure
const MenuItem = {
    id: String,
    name: String,
    description: String,
    price: Number,
    category: String,
    image: String,
    ingredients: Array,
    nutritionInfo: Object
};

// Get all menu items
function getMenuItems() {
    // Returns: Array<MenuItem>
}

// Filter menu by category
function filterByCategory(category) {
    // Parameters: category (string)
    // Returns: Array<MenuItem>
}

// Search menu items
function searchMenuItems(query) {
    // Parameters: query (string)
    // Returns: Array<MenuItem>
}

// Get item by ID
function getItemById(id) {
    // Parameters: id (string)
    // Returns: MenuItem | null
}
```

### Gallery API (`gallery.js`)

```javascript
// Image structure
const GalleryImage = {
    id: String,
    src: String,
    alt: String,
    category: String,
    caption: String,
    thumbnail: String
};

// Initialize gallery
function initGallery() {
    // Sets up image grid and lightbox
}

// Load images
function loadGalleryImages() {
    // Returns: Promise<Array<GalleryImage>>
}

// Open lightbox
function openLightbox(imageId) {
    // Parameters: imageId (string)
}

// Filter gallery
function filterGallery(category) {
    // Parameters: category (string)
}
```

### Item Details API (`item-details.js`)

```javascript
// Display item details
function showItemDetails(itemId) {
    // Parameters: itemId (string)
    // Shows detailed view in modal/page
}

// Update item information
function updateItemInfo(itemId, data) {
    // Parameters: itemId (string), data (Object)
    // Returns: Boolean (success/failure)
}

// Get related items
function getRelatedItems(itemId) {
    // Parameters: itemId (string)
    // Returns: Array<MenuItem>
}
```

### Recipe API (`recipe.js`)

```javascript
// Recipe structure
const Recipe = {
    id: String,
    name: String,
    description: String,
    ingredients: Array,
    instructions: Array,
    prepTime: Number,
    cookTime: Number,
    servings: Number,
    difficulty: String,
    image: String
};

// Get all recipes
function getRecipes() {
    // Returns: Array<Recipe>
}

// Get recipe by ID
function getRecipeById(id) {
    // Parameters: id (string)
    // Returns: Recipe | null
}

// Search recipes
function searchRecipes(query) {
    // Parameters: query (string)
    // Returns: Array<Recipe>
}

// Calculate nutrition
function calculateNutrition(recipeId) {
    // Parameters: recipeId (string)
    // Returns: NutritionInfo
}
```

## 📊 Data Structures

### Menu Item

```javascript
{
    "id": "item_001",
    "name": "Hyderabadi Biryani",
    "description": "Aromatic basmati rice with tender meat",
    "price": 299,
    "category": "main-course",
    "image": "hyderabadi-biryani.jpg",
    "ingredients": ["basmati rice", "mutton", "saffron", "yogurt"],
    "nutritionInfo": {
        "calories": 450,
        "protein": 25,
        "carbs": 55,
        "fat": 15
    },
    "allergens": ["dairy"],
    "spiceLevel": "medium",
    "isVegetarian": false,
    "isVegan": false,
    "preparationTime": 45
}
```

### Recipe

```javascript
{
    "id": "recipe_001",
    "name": "Chicken Tikka",
    "description": "Grilled marinated chicken pieces",
    "ingredients": [
        {
            "name": "chicken breast",
            "quantity": "500g",
            "unit": "grams"
        }
    ],
    "instructions": [
        {
            "step": 1,
            "description": "Marinate chicken with spices",
            "duration": "2 hours"
        }
    ],
    "prepTime": 120,
    "cookTime": 20,
    "servings": 4,
    "difficulty": "medium",
    "image": "chicken-tikka.jpg",
    "tags": ["grilled", "protein", "indian"]
}
```

### Gallery Image

```javascript
{
    "id": "img_001",
    "src": "images/gallery/dish-001.jpg",
    "thumbnail": "images/gallery/thumbs/dish-001.jpg",
    "alt": "Delicious Hyderabadi Biryani",
    "category": "main-course",
    "caption": "Our signature Hyderabadi Biryani",
    "metadata": {
        "photographer": "Food Photographer",
        "date": "2024-01-15",
        "location": "Kitchen Studio"
    }
}
```

## ⚡ Event Handling

### Custom Events

```javascript
// Menu item selected
document.addEventListener('menuItemSelected', (event) => {
    const { itemId } = event.detail;
    showItemDetails(itemId);
});

// Search performed
document.addEventListener('searchPerformed', (event) => {
    const { query, results } = event.detail;
    displaySearchResults(results);
});

// Gallery image clicked
document.addEventListener('galleryImageClicked', (event) => {
    const { imageId } = event.detail;
    openLightbox(imageId);
});
```

### Event Dispatchers

```javascript
// Dispatch menu item selection
function selectMenuItem(itemId) {
    const event = new CustomEvent('menuItemSelected', {
        detail: { itemId }
    });
    document.dispatchEvent(event);
}

// Dispatch search event
function performSearch(query) {
    const results = searchItems(query);
    const event = new CustomEvent('searchPerformed', {
        detail: { query, results }
    });
    document.dispatchEvent(event);
}
```

## 🔗 Integration Points

### External APIs

```javascript
// Contact form submission
async function submitContactForm(formData) {
    // Integration with form handling service
    const response = await fetch('/api/contact', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(formData)
    });
    return response.json();
}

// Newsletter subscription
async function subscribeNewsletter(email) {
    // Integration with email service
    const response = await fetch('/api/newsletter', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({ email })
    });
    return response.json();
}
```

### Analytics Integration

```javascript
// Track page views
function trackPageView(page) {
    if (typeof gtag !== 'undefined') {
        gtag('config', 'GA_MEASUREMENT_ID', {
            page_title: page,
            page_location: window.location.href
        });
    }
}

// Track user interactions
function trackEvent(action, category, label) {
    if (typeof gtag !== 'undefined') {
        gtag('event', action, {
            event_category: category,
            event_label: label
        });
    }
}
```

## ⚙️ Configuration

### Application Configuration

```javascript
const CONFIG = {
    // API endpoints
    api: {
        base: 'https://api.foodmaker.com',
        version: 'v1',
        timeout: 5000
    },
    
    // Feature flags
    features: {
        enableSearch: true,
        enableGallery: true,
        enableRecipes: true,
        enableAnalytics: true
    },
    
    // UI settings
    ui: {
        itemsPerPage: 12,
        animationDuration: 300,
        debounceDelay: 500
    },
    
    // Image settings
    images: {
        lazyLoading: true,
        placeholder: 'images/placeholder.jpg',
        quality: 'high'
    }
};
```

### Environment Variables

```javascript
// Development environment
const DEV_CONFIG = {
    debug: true,
    apiUrl: 'http://localhost:3000',
    enableMockData: true
};

// Production environment
const PROD_CONFIG = {
    debug: false,
    apiUrl: 'https://api.foodmaker.com',
    enableMockData: false
};
```

## 🔒 Security Considerations

### Input Validation

```javascript
// Sanitize user input
function sanitizeInput(input) {
    return input
        .replace(/[<>]/g, '')
        .trim()
        .substring(0, 100);
}

// Validate email format
function validateEmail(email) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
}
```

### Content Security Policy

```html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; 
               script-src 'self' 'unsafe-inline'; 
               style-src 'self' 'unsafe-inline'; 
               img-src 'self' data: https:;">
```

## 📱 Responsive Design API

### Breakpoint Detection

```javascript
// Detect current breakpoint
function getCurrentBreakpoint() {
    const width = window.innerWidth;
    if (width < 768) return 'mobile';
    if (width < 1024) return 'tablet';
    return 'desktop';
}

// Responsive image loading
function loadResponsiveImage(element) {
    const breakpoint = getCurrentBreakpoint();
    const imageSrc = element.dataset[`src${breakpoint}`];
    if (imageSrc) {
        element.src = imageSrc;
    }
}
```

## 🚀 Performance Optimization

### Lazy Loading

```javascript
// Intersection Observer for lazy loading
const imageObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            const img = entry.target;
            img.src = img.dataset.src;
            img.classList.remove('lazy');
            imageObserver.unobserve(img);
        }
    });
});
```

### Debouncing

```javascript
// Debounce function for search
function debounce(func, delay) {
    let timeoutId;
    return function (...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => func.apply(this, args), delay);
    };
}

const debouncedSearch = debounce(performSearch, 300);
```

## 📞 Support & Maintenance

### Error Handling

```javascript
// Global error handler
window.addEventListener('error', (event) => {
    console.error('Application error:', event.error);
    // Send error to monitoring service
    if (CONFIG.features.enableAnalytics) {
        trackEvent('error', 'javascript', event.error.message);
    }
});

// API error handling
async function handleApiError(response) {
    if (!response.ok) {
        const error = await response.json();
        throw new Error(error.message || 'API request failed');
    }
    return response.json();
}
```

---

**API Documentation maintained by**: [Mallele Kranthi Kiran](https://github.com/mallele-kranthi-kiran)

*Last updated: January 2024*