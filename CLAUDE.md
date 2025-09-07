# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static HTML website for Eve Online ship references, specifically focused on PvP ships for new players ("OmniShip"). The site provides a comprehensive reference guide for Eve Online spacecraft.

## Tech Stack

- **Frontend Framework**: Bootstrap 4 (CSS framework)
- **JavaScript Libraries**: 
  - jQuery Slim
  - Modernizr 2.8.3
  - Tether (for Bootstrap tooltips/popovers)
- **Styling**: Custom CSS with Bootstrap
- **No Build System**: Pure HTML/CSS/JS - no bundlers or transpilers needed

## Project Structure

```
/
├── index.html           # Main ship reference page (2MB+ with extensive ship data)
├── sidebar.html         # Alternative sidebar navigation layout
├── test.html           # Test page
├── css/                # Stylesheets
│   ├── bootstrap.min.css
│   ├── main.css        # Primary custom styles
│   └── style.css       # Additional custom styles
├── js/                 # JavaScript files
│   ├── main.js         # Back-to-top scroll functionality
│   └── scripts.js      # Additional scripts
├── images/             # Ship images (300+ files)
└── snippets/           # HTML snippets for different factions
    ├── amarr.html
    ├── caldari.html
    ├── gallente.html
    └── minmatar.html
```

## Development Workflow

### Running the Site
Since this is a static site, you can:
1. Open `index.html` directly in a browser
2. Use a local web server: `python -m http.server 8000` or `python -m SimpleHTTPServer 8000`

### Key Files

- **index.html**: Contains the entire ship database inline with extensive navigation menus
- **BACKUP-INDEX.html**: Backup of the main index file
- **css/main.css**: Primary styles including ship cards, navigation, and responsive layout
- **js/main.js**: Handles smooth scrolling and back-to-top button functionality

## Code Conventions

- Ship data is embedded directly in HTML using Bootstrap cards and grid system
- Ship categories use anchor links with IDs like `#T1BS-3` (Tech 1 Battleship #3)
- Navigation uses Bootstrap dropdowns with alphabetical ship listings
- Responsive design using Bootstrap's grid system (col-md-*, col-lg-*, etc.)

## Important Notes

- The main index.html file is over 2MB and contains thousands of lines of ship data
- Images are stored in `/images/` directory with ship names as filenames
- Site uses Font Awesome icons and Google Fonts (Anton, Teko)
- Cross-browser compatibility handled via Modernizr