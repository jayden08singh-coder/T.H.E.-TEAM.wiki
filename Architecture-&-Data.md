# Architecture and Data

## 7.1 System Overview

Campus Bites is being developed as a browser-based website using standard front-end technologies.

The initial implementation uses:

- HTML to structure the website.
- CSS to control the appearance, layout, and styling.
- JavaScript to provide website functionality and navigation.

The website does not currently require a backend server, database, user accounts, or online ordering system.

The first milestone establishes the website structure and main screens. Restaurant data and recommendation functionality will be introduced in later milestones.

## 7.2 Main Application Components

### User Interface

The user interface contains four initial screens:

- Welcome Page
- Food Category Selection
- Budget Selection
- Dining Preference Selection

### Styling

CSS controls the visual appearance of the website, including colours, spacing, cards, buttons, and page layouts.

### JavaScript Functionality

JavaScript is used to support the website's initial navigation and interactions.

Further selection and recommendation functionality will be added in later milestones.

### Future Restaurant Matching Component

A future component will compare the user's selected food category, budget, and dining preference with the available restaurant information.

This functionality is planned for Milestone 3 and is not part of the initial website foundation.

## 7.3 Information Architecture / Sitemap

The current website structure is:

- Welcome Page
  - Find Food
    - Food Category Selection
      - Budget Selection
        - Dining Preference Selection

Future development will extend this structure to include:

- Restaurant Recommendation
- Restaurant Information
- Try Another Recommendation
- Get Directions

## 7.4 Content and Data Model

| Data Entity | Key Fields | Purpose |
|---|---|---|
| Restaurant | Name, address, image, menu item, price, walking time | Stores and displays restaurant information |
| Food Category | Name, image | Identifies the user's food preference |
| Budget | Minimum price, maximum price | Filters restaurant options based on price |
| Dining Preference | Type | Filters restaurants based on dining style or offerings |

### Current Data Status

The initial website establishes the selection screens and file structure.

A complete restaurant dataset has not yet been implemented. Restaurant information, including names, addresses, prices, menu items, and walking times, will be added during Milestone 3.

The `data.js` file is reserved for supporting data as the project develops.

## 7.5 Technical Constraints

- The application will use a static local dataset.
- Restaurant information will be collected and checked manually.
- Walking times will be based on a fixed starting location at York University Markham Campus.
- No live GPS tracking or backend database is required.
- The website will use standard web technologies and lightweight animations.

## 7.6 Initial Website File Structure

The website is organized into separate folders for structure, styling, JavaScript functionality, and visual assets.

| File or Folder | Purpose |
|---|---|
| `website/index.html` | Main HTML structure of the website |
| `website/css/style.css` | Website styling and layout |
| `website/js/main.js` | Main JavaScript functionality |
| `website/js/data.js` | Reserved for supporting website data |
| `website/assets/images/` | Location for website images |
| `website/assets/icons/` | Location for icons |

This structure keeps the website organized and makes it easier to develop and maintain.