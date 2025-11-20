# Artisan Plomberie - Professional Plumbing Services Website

## Overview
This is a professional static website for a French plumbing service (Artisan Plomberie) based in Lyon and Sèvres. The website provides information about plumbing services, customer testimonials, and contact information.

## Project Structure
- `index.html` - Main landing page with professional plumbing theme
- `index-DagRjCYG.css` - Tailwind CSS styles
- `*.png` - Images and assets for the website
- `server.py` - Simple Python HTTP server for local development

## Technology Stack
- Static HTML/CSS website
- Tailwind CSS for styling with custom color variables
- No JavaScript dependencies (clean, accessible HTML)
- Python HTTP server for development

## Theme & Branding
- **Industry**: Professional Plumbing Services
- **Location**: Lyon & Sèvres, France
- **Color Scheme**: Navy Blue (#1e3a5f), Sky Blue (#0ea5e9), and Orange (#f97316)
- **Services**: Leak detection, drain clearing, water heater installation, plumbing repairs, faucet installation, emergency services 24/7

## Features
- Clean, professional design optimized for service businesses
- No modals or popups - direct tel: and mailto: links for better UX
- Fully responsive layout for mobile, tablet, and desktop
- Professional service cards with icons, descriptions, and bullet points
- Customer testimonials section with 5-star reviews
- Comprehensive footer with service links and contact information
- Accessible navigation with anchor links
- High-contrast, readable text on all cards

## Development
The website runs on a simple Python HTTP server configured to:
- Serve on port 5000
- Bind to 0.0.0.0 for Replit compatibility
- Disable caching for development

## Deployment
Configured for static deployment on Replit, serving files from the root directory.

## Replit Environment Setup
- **Python Version**: Python 3.11
- **Web Server**: Simple HTTP server on port 5000
- **Workflow**: Configured to automatically run `python3 server.py`
- **Deployment**: Static deployment configured, serving files from root directory
- **Development Features**:
  - Server binds to 0.0.0.0 for Replit compatibility
  - Cache-Control headers disabled for development
  - .gitignore configured for Python files and Replit-specific files

## Recent Changes
- 2025-11-20: Navigation cleanup and professional color update
  - Removed "Contact" link from top navigation bar for cleaner, more focused navigation
  - Removed contact CTA section between testimonials and footer
  - Updated color scheme to inspire more confidence and professionalism:
    * Primary: #0f4c81 (deeper professional blue)
    * Secondary: #1a73b8 (stronger blue)
    * Accent: #d97706 (professional amber/orange)
  - Added "Demander un devis" button to Service Card 6 (Interventions d'urgence)
  - Service Card 6 now has both "Appeler maintenant" and "Demander un devis" buttons
  - All changes maintain visual consistency and improve user experience
- 2025-11-20: Website improvements and new category section
  - Fixed logo display by renaming Logo.png to logo.png (now displays correctly)
  - Added new "Besoin d'un plombier à Sèvres ?" category section with three feature cards:
    * Intervention 30min (green icon, clock)
    * 24h/24 - 7j/7 (blue icon, phone)
    * 98% Satisfaits (orange icon, location badge)
  - Improved overall look and feel with enhanced spacing and shadows
  - Added service card hover effects with smooth transform animations
  - Enhanced mobile responsiveness with improved CSS media queries for phones and tablets
  - Updated section backgrounds to alternate between white and gray-50 for better visual hierarchy
  - Increased section padding (py-20) for more breathing room
  - All changes tested and verified on both desktop and mobile views
- 2025-11-20: GitHub project imported to Replit
  - Installed Python 3.11 module
  - Created .gitignore file for Python and Replit files
  - Configured "Web Server" workflow to run server.py on port 5000
  - Set up static deployment configuration
  - Verified website loads correctly with all assets
- 2025-11-20: Enhanced reviews and modal functionality
  - Added horizontal scrollable reviews section with 27+ customer testimonials
  - Reviews from diverse French cities: Paris, Lyon, Marseille, Toulouse, Nice, Nantes, Strasbourg, Bordeaux, Lille, Montpellier, and more
  - All reviews rated 4 or 5 stars with varied plumbing service feedback
  - Implemented phone and quote request pop-up modals
  - All CTA buttons (phone and "Demander un devis") now trigger modals
  - Modal can be closed by clicking outside, close button, or ESC key
  - Added logo.png reference with fallback to existing logo
  - Professional testimonials section with horizontal scroll (mobile-optimized)
- 2025-11-20: Professional plumbing services redesign
  - Transformed site from renovation to plumbing services business
  - Updated branding, colors, and all content to plumbing theme
  - Changed color scheme to professional navy blue, sky blue, and orange
  - Updated all service names to plumbing-specific offerings:
    * Recherche de fuite (Leak detection)
    * Dégorgement (Drain clearing)
    * Chauffe-eau électrique (Electric water heater)
    * Réparation fuite d'eau (Water leak repair)
    * Robinetterie (Faucet installation)
    * Interventions d'urgence (Emergency services)
  - Redesigned service cards with icons, descriptions, and bullet points
  - Removed all phone modal popups for better UX
  - Added direct tel: and mailto: links throughout
  - Created professional testimonials section with 3 customer reviews
  - Improved text readability with high contrast and proper spacing
  - Updated footer to comprehensive 4-column layout
  - Added proper semantic HTML and accessibility improvements
  - Optimized for mobile responsiveness
