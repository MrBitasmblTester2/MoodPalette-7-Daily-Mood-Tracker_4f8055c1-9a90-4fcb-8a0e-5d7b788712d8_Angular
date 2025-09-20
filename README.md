# MoodPalette-7-Daily-Mood-Tracker_4f8055c1-9a90-4fcb-8a0e-5d7b788712d8_Angular

A simple and visually appealing web app that allows users to log their daily moods and view them as a colorful calendar heatmap.

## Tech Stack

- Angular

## Requirements

- Mood selection interface (use emoji or color buttons for mood selection)
- Calendar heatmap display (map moods to colors and show them on a monthly grid)
- Local storage persistence (save moods locally so data stays after refresh)

## Installation

Prerequisites:
- Node.js (14+)
- npm
- Angular CLI

Steps:
bash
# Install Angular CLI globally
npm install -g @angular/cli

# Clone this repository
git clone https://github.com/your-username/MoodPalette-7-Daily-Mood-Tracker_4f8055c1-9a90-4fcb-8a0e-5d7b788712d8_Angular.git
cd MoodPalette-7-Daily-Mood-Tracker_4f8055c1-9a90-4fcb-8a0e-5d7b788712d8_Angular

# Install dependencies
npm install


No environment variables are required for this project.

## Usage

bash
# Run the development server
ng serve --open


The app will be available at http://localhost:4200.

## Implementation Steps

1. Initialize a new Angular project using the Angular CLI.
2. Generate `MoodSelectorComponent` for selecting daily moods.
3. Generate `HeatmapCalendarComponent` to display the mood heatmap.
4. Define a `LocalStorageService` to handle saving and loading moods.
5. Implement the mood selection interface with emoji/color buttons.
6. Map mood entries to color values and render them on a calendar grid.
7. Integrate components in `AppComponent` and set up data binding.
8. Test local storage persistence and UI responsiveness.

_No API endpoints are needed since data is stored locally._