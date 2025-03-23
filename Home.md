Welcome to the travel_adapter_finder wiki!

  # Travel Adapter Finder Wiki

  Welcome to the Travel Adapter Finder wiki! This repository contains the code for [traveladapterfinder.com](https://traveladapterfinder.com), a user-friendly website that helps users find the correct travel adapters for different countries.

  ## Project Overview

  Travel Adapter Finder is designed to help users (particularly Norwegian travelers) determine which power adapters they need when traveling to different countries. The site features:

  - SVG visualizations of different plug types
  - Country-specific adapter information
  - Affiliate links to local Norwegian retailers

  ## Technical Details

  ### Architecture

  - **Frontend-only**: Static HTML, CSS, and JavaScript
  - **Hosting**: GitHub Pages with custom domain (traveladapterfinder.com)
  - **Analytics**: Google Analytics (G-1BQ314XBQ6)
  - **Cookie Consent**: Iubenda (siteId: 3973201)

  ### Directory Structure

  travel_adapter_finder/
  ├── CNAME               # Domain configuration
  ├── index.html          # Main homepage
  ├── adapters/
  │   └── norway.html     # Norway-specific adapter information
  ├── css/
  │   └── style.css       # Global styles
  ├── js/
  │   ├── main.js         # Core functionality
  │   ├── plug-types.js   # Plug type definitions and mappings
  │   └── plug-display.js # SVG generation and display logic
  └── images/
      └── [adapter images for fallback]

  ### Key Components

  #### Plug Types System

  The `plug-types.js` file contains definitions of different plug types used around the world, with mappings between countries and their corresponding plug types. This allows the system to display the correct plug types for each country.

  #### SVG Visualization

  Instead of using static images, the site dynamically generates SVG representations of different plug types via the `plug-display.js` file. This approach provides:

  - Scalable graphics that look crisp on all devices
  - Faster loading times compared to images
  - Consistent visual styling

  #### Affiliate Integration

  The site includes affiliate links to Norwegian retailers like:
  - Elkjøp
  - Power
  - Clas Ohlson

  ## Development

  ### Local Development

  To run the site locally:
  1. Clone the repository
  2. Run a local server:
     ```bash
     python -m http.server
  3. Visit http://localhost:8000 in your browser

  Making Changes

  When making changes to the codebase:
  1. Follow the existing coding style and patterns
  2. Test on multiple browsers and screen sizes
  3. Verify analytics and cookie consent remain functional

  Adding New Countries

  To add support for a new country:
  1. Create a new HTML file in the adapters/ directory
  2. Add the country's plug types to plug-types.js
  3. Update the navigation links in all pages
  4. Add appropriate affiliate links for the country

  Compliance

  Privacy Considerations

  The site implements:
  - Google Analytics tracking with cookie consent
  - Iubenda cookie banner and privacy policy
  - Transparent affiliate link disclosure

  Required Services in Privacy Policy

  The following services should be listed in the privacy policy:
  - Google Analytics
  - GitHub Pages
  - Fastly CDN
  - Affiliate links to retailers

  Future Enhancements

  Planned improvements include:
  - Adding more country pages
  - Enhanced interactive features
  - Improved mobile experience
  - More detailed adapter specifications
