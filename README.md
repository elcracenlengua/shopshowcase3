# Modern Shop Manager 🏪

A comprehensive, automated shop management system that allows you to manage products and categories through Python, with beautiful, responsive HTML interfaces that read directly from JSON data.

## ✨ Features

### 🎨 Visual Design
- **Modern Glassmorphism UI** with backdrop blur effects
- **Smooth animations** powered by Anime.js
- **Responsive design** that works on all devices
- **Beautiful gradients** and visual effects
- **Professional typography** and spacing

### 🛍️ Shop Features
- **Category Management** - Organize products by categories
- **Product Management** - Add, edit, delete products with rich details
- **Search Functionality** - Search through categories and products
- **Shopping Cart** - Persistent cart using localStorage
- **Product Details** - Images, descriptions, features, ratings
- **Stock Management** - Track inventory levels

### 🔧 Management Tools
- **Python CLI Interface** - Easy product management
- **JSON Data Storage** - Simple, portable data format
- **Automatic ID Generation** - Unique IDs for all items
- **Data Validation** - Input validation and error handling
- **Statistics** - View shop analytics and metrics

## 📁 Project Structure

```
output/
├── index.html          # Main categories page
├── products.html       # Products listing page
├── products.json       # Product data storage
├── shop_manager.py     # Python management tool
└── README.md          # This file
```

## 🚀 Getting Started

### 1. Run the Management Tool

```bash
python shop_manager.py
```

This will start the interactive management interface where you can:
- Add/edit categories
- Add/edit products
- Generate the website
- View statistics

### 2. Add Your First Category

1. Select option `1` (Add Category)
2. Enter category details:
   - ID: `electronics`
   - Name: `Electronics`
   - Description: `Latest tech gadgets`
   - Icon: `fas fa-microchip`
   - Color: `#667eea`

### 3. Add Your First Product

1. Select option `3` (Add Product)
2. Choose your category
3. Enter product details:
   - Name: `Wireless Earbuds`
   - Price: `79.99`
   - Stock: `50`
   - Description: `Premium wireless earbuds`
   - Features: `Noise Cancellation`, `24hr Battery`, etc.

### 4. Generate Website

Select option `7` (Generate Website) to create the complete website with your data.

## 🎨 Customization

### Colors and Styling

The system uses CSS custom properties for easy theming. Key colors:
- Primary gradient: `#667eea` to `#764ba2`
- Success: `#27ae60`
- Warning: `#f39c12`
- Error: `#e74c3c`

### Icons

Uses Font Awesome 6.4.0. Popular icon classes:
- Electronics: `fas fa-microchip`
- Fashion: `fas fa-tshirt`
- Home: `fas fa-home`
- Books: `fas fa-book`
- Sports: `fas fa-running`
- Food: `fas fa-utensils`

### Product Images

Use high-quality images from:
- Unsplash: `https://images.unsplash.com/photo-id?w=400&h=400&fit=crop`
- Your own CDN
- Local images (place in same directory)

## 📱 Telegram Web App Features

When used as a Telegram Web App:
- **Smooth transitions** between pages
- **Native back button** support
- **Loading indicators** for better UX
- **Alert dialogs** for cart and notifications
- **Closing confirmation** to prevent accidental exits

## 🔍 Search Functionality

### Categories Page
- Search by category name
- Search by category description
- Real-time filtering as you type

### Products Page
- Search by product name
- Search by product description
- Search by product features
- Category-specific filtering

## 🛒 Cart Features

- **Persistent storage** using localStorage
- **Quantity tracking** for multiple items
- **Stock validation** prevents overselling
- **Total calculation** with formatted prices
- **Visual feedback** when items are added

## 📊 Management Commands

### Add Category
```bash
# Interactive prompt for category details
Category ID: electronics
Category Name: Electronics
Description: Latest tech gadgets
Icon: fas fa-microchip
Color: #667eea
```

### Add Product
```bash
# Interactive prompt for product details
Product Name: Wireless Earbuds Pro
Price: 79.99
Stock: 50
Description: Premium wireless earbuds...
Features: Noise Cancellation, 24hr Battery, Bluetooth 5.0
Image URL: https://images.unsplash.com/photo-xxx
```

### Statistics
Shows:
- Total categories and products
- Category breakdown
- Stock levels
- Low stock alerts

## 🌟 Best Practices

### Product Images
- Use square images (400x400px recommended)
- High quality, professional photos
- Consistent lighting and background
- Multiple angles if possible

### Product Descriptions
- Clear, concise benefits
- Key features highlighted
- Technical specifications
- Usage instructions

### Pricing Strategy
- Use originalPrice > price for discounts
- Competitive pricing research
- Consider psychological pricing ($79.99 vs $80)
- Bundle deals for multiple items

### Stock Management
- Regular inventory updates
- Low stock alerts (≤ 5 items)
- Seasonal adjustments
- Supplier lead times

## 🛠️ Technical Details

### Browser Support
- Modern browsers with ES6+ support
- WebGL for animations
- Local Storage for cart
- Fetch API for data loading

### Performance
- Lazy loading animations
- Optimized images
- Minimal JavaScript footprint
- CSS-based transitions

### Security
- Input validation
- XSS prevention
- Data sanitization
- HTTPS recommended

## 🎨 Visual Effects

### Animations
- **Staggered card animations** on load
- **Hover effects** with scale and shadow
- **Smooth transitions** between states
- **Loading spinners** for feedback

### Glassmorphism
- **Backdrop blur** for modern look
- **Translucent backgrounds**
- **Subtle borders** and shadows
- **Layered depth** effects

## 📈 Future Enhancements

Potential features to add:
- User authentication
- Order management
- Payment integration
- Inventory alerts
- Analytics dashboard
- Multi-language support
- SEO optimization
- PWA capabilities

## 🤝 Contributing

Feel free to:
- Report bugs
- Suggest features
- Submit pull requests
- Share improvements

## 📄 License

This project is open source. Feel free to use, modify, and distribute.

---

**Enjoy building your modern shop!** 🚀

For questions or support, please refer to the documentation or create an issue.