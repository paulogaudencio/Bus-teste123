# Bus Broker - Landing Page

## Overview

This is the landing page for Bus Broker, a comprehensive platform for automated vehicle rental quotations. The landing page is built with modern web technologies and provides a complete user experience from initial quote request to account creation.

## Project Structure

```
/Users/EDUKE/Projects/Teste_123/
├── index.html          # Main HTML file with complete page structure
├── styles.css          # Comprehensive CSS stylesheet
├── script.js           # JavaScript for interactive features
├── Ideia-BusBroker.md  # Original project concept and requirements
└── README.md           # This documentation file
```

## Features

### 1. **Responsive Design**
- Mobile-first approach
- Fully responsive across all devices
- Optimized for performance

### 2. **Multi-Step Quote Form**
- 3-step progressive form with validation
- Real-time price calculation (ready for AI integration)
- User-friendly interface with progress indicators

### 3. **Interactive Elements**
- Smooth scrolling navigation
- Mobile menu toggle
- Password strength indicator
- Form validation with error messages
- Animation on scroll

### 4. **Sections**
- Hero section with call-to-action
- Value propositions
- Features overview
- How it works process
- Quote form
- Pricing plans
- Contact footer

## Form Details

### Step 1: Travel Details
- Date selection (start and end)
- Origin and destination
- Transport type (People/Goods)
- Number of passengers (conditional)
- Trip type (One-way/Round trip)

### Step 2: Budget Details and Options
- Full address details
- Children traveling option
- Additional observations
- Price selection (Basic/Premium/Luxury)
- Authentication notice

### Step 3: Your Data
- Personal/Company information
- Tax ID (NIF/NIPC)
- Contact details
- Password creation with strength indicator
- Terms and conditions acceptance

## Technical Implementation

### HTML Structure
- Semantic HTML5 elements
- Accessibility-friendly markup
- SEO-optimized meta tags
- Google Fonts integration

### CSS Features
- CSS custom properties (variables)
- Flexbox and Grid layouts
- Smooth transitions and animations
- Mobile-responsive breakpoints
- BEM-inspired naming convention

### JavaScript Functionality
- Vanilla JavaScript (no dependencies)
- Form validation and error handling
- Step navigation
- Real-time field validation
- Password strength checking
- Smooth scroll behavior
- Intersection Observer for animations

## Browser Compatibility
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Installation

1. Clone or download the project files
2. No build process required - static files
3. Open `index.html` in a web browser
4. For development, use a local server:
   ```bash
   python -m http.server 8000
   # or
   npx serve
   ```

## Customization

### Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #64748b;
    /* etc... */
}
```

### Content
- Update text content directly in `index.html`
- Modify form fields as needed
- Add/remove sections as required

### Pricing
Update pricing options in the HTML and adjust the `calculatePrices()` function in `script.js` for dynamic pricing.

## Future Enhancements

1. **Backend Integration**
   - Connect form to API endpoints
   - Implement real user authentication
   - Database storage for quotes

2. **AI Integration**
   - Connect to AI pricing engine
   - Dynamic route calculation
   - Smart supplier matching

3. **Additional Features**
   - User dashboard
   - PDF generation
   - Email notifications
   - Payment gateway integration

## Performance Optimization

- Minimal external dependencies
- Optimized CSS with minimal specificity
- Efficient JavaScript with event delegation
- Lazy loading ready for images
- CSS animations use transform/opacity for better performance

## SEO Considerations

- Semantic HTML structure
- Meta description included
- Proper heading hierarchy
- Mobile-friendly design
- Fast loading times

## Maintenance

- Code is well-commented
- Modular CSS structure
- Clear JavaScript functions
- Easy to extend and modify

## License

This project is part of the Bus Broker platform. All rights reserved.

## Support

For questions or issues related to the landing page, please refer to the main Bus Broker documentation or contact the development team.