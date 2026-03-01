# BrightSmile Dental Care - Website Specification

## Project Overview
- **Project Name**: BrightSmile Dental Care Website
- **Type**: Single-page responsive website
- **Core Functionality**: Premium dental clinic website with booking capabilities
- **Target Users**: Patients seeking dental services, families, individuals

## UI/UX Specification

### Layout Structure
- **Header**: Fixed navigation with logo and menu links
- **Hero**: Full-viewport hero section with background image
- **About**: Two-column layout (text + stats)
- **Services**: Grid-based card layout (3 columns desktop, 2 tablet, 1 mobile)
- **Why Choose Us**: 4-column grid of feature cards
- **Testimonials**: Horizontal card carousel/grid
- **Appointment**: Centered form with card styling
- **Footer**: 4-column layout with contact info and map

### Responsive Breakpoints
- **Desktop**: 1200px+
- **Tablet**: 768px - 1199px
- **Mobile**: < 768px

### Visual Design

#### Color Palette
- **Primary White**: #FFFFFF
- **Secondary White**: #F8F9FA
- **Primary Black**: #1A1A2E
- **Accent Black**: #16213E
- **Royal Blue**: #0066CC
- **Royal Blue Dark**: #004999
- **Royal Blue Light**: #E6F0FA
- **Gold Accent**: #D4AF37
- **Text Gray**: #666666
- **Border Gray**: #E0E0E0

#### Typography
- **Heading Font**: 'Playfair Display', serif (for elegance/luxury)
- **Body Font**: 'Poppins', sans-serif (modern, clean)
- **Hero Title**: 56px (desktop), 36px (mobile)
- **Section Titles**: 42px (desktop), 28px (mobile)
- **Subheadings**: 24px
- **Body Text**: 16px
- **Small Text**: 14px

#### Spacing System
- **Section Padding**: 100px vertical (desktop), 60px (mobile)
- **Container Max Width**: 1200px
- **Card Padding**: 30px
- **Element Gap**: 20px

#### Visual Effects
- **Box Shadows**: 0 10px 40px rgba(0,0,0,0.1)
- **Hover Shadow**: 0 20px 60px rgba(0,0,0,0.15)
- **Border Radius**: 12px (cards), 8px (buttons), 50% (avatars)
- **Transitions**: all 0.4s cubic-bezier(0.4, 0, 0.2, 1)

### Components

#### Navigation
- White background with subtle shadow on scroll
- Logo on left, menu links on right
- Mobile: hamburger menu
- Active link: royal blue underline

#### Hero Section
- Full viewport height (100vh)
- Dark overlay on background image
- Centered content with title, tagline, CTA button
- Floating dental illustration elements (optional)

#### About Section
- Left: descriptive text about the clinic
- Right: stats cards (10+ years, 5000+ patients, etc.)
- Subtle background pattern

#### Services Cards
- Icon at top (using Unicode/symbols)
- Service name
- Brief description
- Hover: lift effect with blue border accent

#### Why Choose Us Cards
- Icon with blue background circle
- Title and description
- Hover: scale effect

#### Testimonial Cards
- Patient avatar (placeholder)
- 5-star rating
- Review text
- Patient name and date

#### Booking Form
- White card on light background
- Floating labels or clean input styling
- Service dropdown with all services
- Date and time pickers
- Submit button with loading state
- Success popup/modal

#### Footer
- Dark background (#1A1A2E)
- Contact info column
- Quick links column
- Map placeholder
- Social icons
- Copyright bar

## Functionality Specification

### Core Features
1. **Smooth Scrolling**: All anchor links scroll smoothly
2. **Sticky Navigation**: Header becomes solid on scroll
3. **Mobile Menu**: Hamburger toggle for mobile
4. **Form Validation**: Required fields, email format, phone format
5. **Form Submission**: Show success popup, prevent default
6. **Scroll Animations**: Elements fade/slide in on scroll

### User Interactions
- Navigation links scroll to sections
- CTA buttons scroll to booking form
- Form inputs have focus states
- Cards have hover effects
- Mobile menu opens/closes

### Form Validation Rules
- Full Name: Required, min 2 characters
- Phone: Required, valid phone format
- Email: Required, valid email format
- Service: Required selection
- Date: Required, must be today or future
- Time: Required selection

### Success Popup
- Modal overlay
- Checkmark icon
- Thank you message
- Close button
- Auto-close after 5 seconds or click

## Acceptance Criteria
1. ✅ Page loads without errors
2. ✅ All 7 sections visible and properly styled
3. ✅ Navigation works and scrolls smoothly
4. ✅ Mobile responsive on all breakpoints
5. ✅ Form validation shows errors for invalid inputs
6. ✅ Form shows success popup on valid submission
7. ✅ All hover effects work smoothly
8. ✅ Colors match specification exactly
9. ✅ Typography is consistent throughout
10. ✅ No external framework dependencies

## File Structure
```
/dentel-clinic/
├── index.html
├── styles.css
└── script.js
```

