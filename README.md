# Appetizers — Restaurant Menu Application

An iOS restaurant-menu application focused on browsing appetizers, viewing item details, and exploring a simple order and account experience.

## Features

- Browse appetizer items.
- View item details.
- Display menu data using dedicated model types.
- Manage an order using the order-related screens and models.
- Present account-related UI.
- Load and display remote images with reusable image and loading components.

## Built With

- Swift
- SwiftUI
- Codable / Decodable data models
- View-model based screen organisation
- URLSession networking
- Reusable UI components

## Project Structure

```text
Appetizers/
├── Model/          # Appetizer, order and user models
├── Screens/        # Appetizer list, detail, order and account screens
├── Utilities/      # Networking, errors and extensions
└── Views/          # Buttons, image, cell and loading components
```

## Run Locally

1. Clone this repository.
2. Open the Xcode project inside the `Appetizers` directory.
3. Select the app scheme and an available iOS simulator.
4. Build and run.

## Scope

This repository demonstrates the menu, item-detail, order and account UI flows. A payment gateway is not included.

## Engineering Follow-ups

- Add unit tests for model decoding and order calculations.
- Add explicit network error and empty-state coverage.
- Review image-loading cancellation and caching behaviour.
- Keep any service credentials outside source control.

## Screenshots

Screenshots are not included yet. Add captures from a real simulator run here when available.

## Repository

[Browse the source code](https://github.com/bharadwaj23456/Appetizer-s)
