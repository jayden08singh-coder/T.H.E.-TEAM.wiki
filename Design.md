# Project Design

## 1. Project Overview

### 1.1 Problem Statement

Students at York University Markham Campus don't always know where nearby food spots are and can spend too much time searching for places to eat between classes. Our website helps solve this problem by showing students nearby food options and where they are located. It provides an interactive way to explore food choices and find options that match their preferences.

### 1.2 Users & Context

**Primary users:**
- York University Markham students, especially first-year students who are new to campus.
- Prospective students and visitors who want to become familiar with the surrounding area.

**User needs:**
- Easily find nearby food locations.
- Learn about the area surrounding campus.
- Access restaurant and location information quickly.

**Context and constraints:**
- The website will be accessible on phones, laptops, and tablets.
- The website will be designed to accommodate different accessibility needs.
- Information should be quick to find because students often use the website during breaks between classes.

### 1.3 Value Proposition

Finding food near York University Markham Campus can be difficult for students who are unfamiliar with the area or looking for convenient food options between classes. Our website makes it easier to find information about nearby food spots by providing it in one place. Unlike general map or review apps, our website is designed for students and includes an interactive experience that makes discovering food options more engaging. This helps students save time, find new places to eat, and make choices based on their needs and preferences.

### 1.4 Goals and Non-Goals

**Goals (in scope):**
- Create a clear map or location display showing nearby food options.
- Include walking distance or walking time so users can judge whether a restaurant fits their schedule.
- Allow users to filter food options using preferences and budget.
- Test the application using different food preferences and budgets.
- Collect basic user feedback to evaluate whether the website is helpful.

**Non-Goals (out of scope):**
- In-app ordering, delivery, or payment processing.
- Live table booking or real-time seating availability.
- User accounts or collection of personal information.
- A complex restaurant database or live restaurant data integration.

## 2. Requirements

### 2.1 User Stories (MoSCoW Priorities)

| ID | As a... | I want... | So that... | Priority |
|---|---|---|---|---|
| US-01 | Hungry student on a short class break | To tap illustrated food cards to select my craving and budget | I can pick what I feel like eating without reading dense menus | Must Have |
| US-02 | User deciding where to eat | To see the walking time and a Get Directions link on the result card | I know how far the restaurant is and can decide if I have time to walk there | Must Have |
| US-03 | Indecisive student | To tap a Try Another Restaurant button on the result screen | I can find another option without re-entering my preferences | Must Have |
| US-04 | Student using mobile data | To experience a lightweight matching animation that reveals results in under two seconds | The discovery experience feels engaging without using excessive battery or data | Should Have |
| US-05 | Student with accessibility needs or using a laptop | To navigate cards and buttons using keyboard focus and clear, high-contrast text | I can use the website comfortably on different devices | Should Have |
| US-06 | Budget-conscious student | To filter for student discounts or deals around Markham Campus | I can save money on everyday meals between lectures | Could Have |

### 2.2 Acceptance Criteria (Given / When / Then)

**US-01: Craving and Budget Selection**

Scenario 1.1: Selecting food preferences

- Given a student is on the Choose Your Craving screen,
- When they select a food category and budget,
- Then the selected options should be visibly highlighted and the Find My Meal button should become available.

**US-02: Walking Time and Directions**

Scenario 2.1: Opening walking directions

- Given a student is viewing a restaurant result card showing the restaurant name and walking time,
- When they select the Get Directions button,
- Then the website should open Google Maps or Apple Maps with directions from the York University Markham Campus.

**US-03: Try Another Restaurant**

Scenario 3.1: Finding an alternative restaurant

- Given a student is viewing a recommended restaurant,
- When they select Try Another Restaurant,
- Then the website should display a different nearby option that matches their original preferences, if another match is available.

**US-04: Matching Animation**

Scenario 4.1: Displaying the search animation

- Given a student has selected their food preferences,
- When they select Find My Meal,
- Then a short matching animation should appear before the restaurant result is displayed.

**US-05: Keyboard Accessibility**

Scenario 5.1: Navigating using a keyboard

- Given a student is using the website on a laptop,
- When they navigate through the website using the keyboard,
- Then interactive cards and buttons should be reachable and show a visible focus indicator.

**US-06: Student Deals**

Scenario 6.1: Viewing student deals

- Given a student is browsing food options,
- When they select the student deals or discounts filter,
- Then the website should display available options marked as student deals, if any are included in the dataset.

### 2.3 Assumptions and Constraints

**Technical constraints:**
- The application will run entirely in a web browser using a static local dataset rather than a backend database.
- Walking times will be calculated from a fixed starting point at York University Markham Campus rather than using live GPS permissions.
- Directions will open through Google Maps or Apple Maps.

**Time and scope constraints:**
- Development will focus on the four core screens: Welcome, Craving, Loading, and Result.
- The initial version will include approximately 15–25 manually researched food locations within walking distance of campus.

**Skills and development limits:**
- The project will use standard web technologies rather than complex mobile app or game engine frameworks.
- Visual transitions and animations will use simple CSS animations.

**Data accuracy:**
- Menu items, photos, prices, and walking times will be approximate information rather than live restaurant feeds.
- Graphics, food icons, and photos will use royalty-free or open-source resources where possible.

**Privacy and security:**
- The website will be anonymous and will not collect personal information.
- Users will not need to create accounts or provide emails or phone numbers.
- The website will not process payments or orders.