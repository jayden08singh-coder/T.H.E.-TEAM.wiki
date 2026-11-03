# Architecture and Data

## 7.1 System Overview

The application will run entirely inside the user's web browser. It will not require downloads, user accounts, or complex backend servers.

Restaurant names, photos, prices, menu items, and walking times will be stored in a lightweight local dataset. When a student selects food preferences, the website will use those preferences to filter the available restaurant options and display a matching result.

When a student selects Get Directions, the website will open a map application with directions from York University Markham Campus.

## 7.2 Main Application Components

**User Interface:**

- Displays the Welcome, Preference Selection, Loading, and Restaurant Result screens.
- Provides buttons, food cards, and selection options.

**Preference Selection:**

- Allows users to choose a food category.
- Allows users to select a budget.
- Allows users to select a preferred dining style.

**Restaurant Matching Logic:**

- Compares the user's selected preferences with the restaurant dataset.
- Filters restaurants based on food category, budget, and dining preferences.
- Displays a matching restaurant when one is available.

**Restaurant Data:**

- Stores restaurant names, addresses, images, menu items, approximate prices, and walking times.
- Provides the information used to display restaurant recommendations.

**Navigation:**

- Opens external map applications when users select Get Directions.
- Allows users to return to the preference screen or view another restaurant.

## 7.3 Information Architecture / Sitemap

The main navigation structure is:

- Welcome Screen
  - Find Food
    - Food and Preference Selection
      - Loading / Matching Screen
        - Restaurant Result
          - Get Directions
          - Try Another Spot
          - Change Preferences

## 7.4 Content and Data Model

| Data Entity | Key Fields | Purpose |
|---|---|---|
| Restaurant | Name, address, image, menu item, price, walking time | Stores and displays restaurant information |
| Food Category | Name, image | Identifies the user's food preference |
| Budget | Minimum price, maximum price | Filters restaurant options based on price |
| Dining Preference | Type | Filters restaurants based on dining style or offerings |

## 7.5 Technical Constraints

- The application will use a static local dataset.
- Restaurant information will be collected and checked manually.
- Walking times will be based on a fixed starting location at York University Markham Campus.
- No live GPS tracking or backend database is required.
- The website will use standard web technologies and lightweight animations.