# Project Design

## 1. Project Overview

### Problem

York University Markham students may have difficulty finding affordable food options near campus. Students may not know what restaurants are nearby, how much they cost, or how long it takes to walk to them.

### Proposed Solution

Our project is a simple, interactive food discovery website designed to help York University Markham students find nearby restaurants based on their preferences.

Users can select the type of food they want, choose a budget, and select their preferred dining experience. The website will then recommend a suitable restaurant and display useful information.

### Target Users

- York University Markham students, especially first-year students.
- Students who are unfamiliar with the surrounding area.
- Visitors looking for nearby food options.

### Project Goals

- Help students discover nearby restaurants.
- Make it easier to find food within a preferred budget.
- Display useful restaurant information, including location and walking time.
- Provide a simple and easy-to-use experience.

### Project Scope

Our project will focus on restaurant discovery and recommendations.

The website will not include:
- Online food ordering or delivery.
- Online payments.
- Restaurant reservations.
- User accounts or saved profiles.


### Current Implementation — Milestone 1

The first development milestone focuses on creating the initial website foundation and establishing the main user flow.

The website currently contains four screens:

1. Welcome Page — Introduces Campus Bites and provides a Find Food button.
2. Food Category Selection — Presents food categories such as burgers, pizza, Asian food, wraps, warm meals, and drinks and snacks.
3. Budget Selection — Allows users to view budget options of Under $10, Under $15, and Flexible Budget.
4. Dining Preference Selection — Presents Quick & Casual, Sit Down Meal, and Takeout options.

The purpose of this milestone is to establish the website's layout, visual design, screen structure, and initial navigation.

### Features Planned for Later Milestones

The following features are part of the overall project plan but are not included in the initial website foundation:

- Saving and carrying user preferences throughout the selection process.
- Matching user selections with restaurant information.
- Displaying restaurant recommendations.
- Providing restaurant addresses, prices, and approximate walking times.
- Allowing users to explore alternative recommendations.

These features will be developed in later milestones.
---

## 2. User Stories

### US-01: Select Food Preference

As a student, I want to select the type of food I am interested in so that I can find restaurants that match my craving.

**Priority:** Must Have

### US-02: Select a Budget

As a student, I want to choose my preferred budget so that I can find food options within my price range.

**Priority:** Must Have

### US-03: Select Dining Preference

As a student, I want to select whether I prefer quick and casual food, a sit-down meal, or takeout so that the recommendation suits my needs.

**Priority:** Must Have

### US-04: View a Restaurant Recommendation

As a student, I want to receive a restaurant recommendation based on my selections so that I can discover nearby places to eat.

**Priority:** Must Have

### US-05: View Restaurant Information

As a student, I want to see information about the recommended restaurant, including its name, location, food options, and approximate walking time, so that I can decide whether to visit.

**Priority:** Must Have

### US-06: Try Another Recommendation

As a student, I want to try another recommendation so that I can explore different food options.

**Priority:** Should Have

---

## 3. Acceptance Criteria

### US-01: Select Food Preference
- The website displays different food categories.
- Users can select a food category.
- The selected category is visually distinguishable.

### US-02: Select a Budget
- The website displays available budget options.
- Users can select a budget.
- The selected budget is used when generating a recommendation.

### US-03: Select Dining Preference
- Users can choose between quick and casual, sit-down meal, and takeout.
- The selected preference is used when generating a recommendation.

### US-04: View a Restaurant Recommendation
- After making their selections, users can view a restaurant recommendation.
- The recommendation should match the selected preferences as closely as possible.

### US-05: View Restaurant Information
- The result displays the restaurant name and location.
- The result displays relevant food information and approximate walking time.
- Users can access directions to the restaurant.

### US-06: Try Another Recommendation
- Users can request another recommendation.
- Users can return to the selection process and change their preferences.

---

## 4. Assumptions and Constraints

### Assumptions

- The website will initially focus on restaurants near York University Markham.
- Restaurant information will be stored in a small, predefined dataset.
- Restaurant recommendations will be based on the user's selected preferences.
- Walking times and restaurant information will be approximate.
- Directions can open an external map application.

### Constraints

- The project will be developed within the course timeline.
- The website will use a simple design and straightforward interactions.
- The project will not require user accounts or a complex backend.
- Restaurant information may need to be entered and updated manually.
- The website will prioritize its core recommendation features over additional functionality.

---

## 5. Project Success

The project will be considered successful when users can:

1. Open the website and navigate through the selection process.
2. Select their food preference, budget, and dining preference.
3. Receive a suitable nearby restaurant recommendation.
4. View useful information about the recommended restaurant.
5. Try another recommendation or access directions.