# Vehicle Collision Warning Simulation

## Overview

This project is a PC-based simulation that visually demonstrates a rear collision warning and alert system for vehicles traveling in a single lane. The application simulates the distance between two vehicles—a Leader and a Follower—and provides real-time safety feedback based on their proximity.

## Features

- **Visual Road Scene:** Realistic, professional automotive interface with two vehicles (Leader and Follower) on a single-lane road.
- **Real-Time Distance Input:** Adjust the distance between vehicles using a slider or input field, with immediate visual feedback.
- **Safety States:**
  - **Safe (Green):** Distance > 20 feet
  - **Warning (Amber):** Distance ≤ 20 feet
  - **Alert (Red):** Distance ≤ 10 feet (critical)
- **Status Indicators:** Clear, high-contrast color indicators for each safety state.
- **Random Distance Button:** Randomly varies the distance between vehicles, triggering warnings and alerts as appropriate.
- **Smooth Animations:** Elegant transitions and micro-interactions for a premium user experience.
- **Responsive Design:** Optimized for various screen sizes.

## Design Approach

- Automotive-grade interface with premium materials and typography
- Clean geometric vehicle representations on a realistic road layout
- High-contrast safety colors: green (safe), amber (warning), red (alert)
- Professional, safety-focused design with clear visual indicators

## App Structure

- **Single-Page Simulation:** Modular components for easy maintenance and scalability
- **Vehicle Visualization Component:** Shows the Leader and Follower vehicles on the road
- **Distance Control Panel:** Allows manual or random adjustment of the distance
- **Status Indicator System:** Displays current safety state

## Usage

1. **Adjust Distance:** Use the slider or input field to set the distance between the Leader and Follower vehicles.
2. **Observe Feedback:** The UI updates in real time, changing colors and displaying warnings/alerts as the distance changes.
3. **Randomize Distance:** Click the randomize button to simulate varying traffic conditions.

## Getting Started

1. Clone this repository to your local machine.
2. Install dependencies (see below for stack details).
3. Run the application and interact with the simulation in your browser.

## Tech Stack

- [Your chosen frontend framework, e.g., React, Vue, Svelte, etc.]
- [Styling solution, e.g., CSS Modules, Styled Components, Tailwind CSS, etc.]
- [Animation library, if any]

## Contributing

Contributions are welcome! Please open issues or submit pull requests for improvements or bug fixes.

## License

[Specify your license here]

---

*Developed by Keith Johnson*
