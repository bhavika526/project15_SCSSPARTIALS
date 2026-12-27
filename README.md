PixelKit - SCSS Component Library

Project Overview
PixelKit is a reusable UI component library developed using SCSS partials, HTML and CSS.
The project demonstrates how SCSS helps organize styles into reusable and maintainable files. 
It uses variables, mixins, nesting and partials to create consistent user interface components.

Technologies Used
HTML5
CSS3
SCSS / Sass
JavaScript is not required for the core components.
Node.js and npm
Dart Sass compiler

Implementation Steps
Step 1: Set Up SCSS Folder Structure
Created separate folders for abstracts, base styles, components and layout.

Step 2: Create Variables and Mixins
Created reusable variables for colors, typography, spacing, border radius, shadows and responsive breakpoints.
Created mixins for Flexbox, responsive layouts, buttons and cards.

Step 3: Develop Component SCSS Files
Developed reusable component styles for:
Buttons
Cards
Badges
Alert messages
Forms
Navigation bar
Responsive layouts

Step 4: Compile to CSS
Used Dart Sass to compile the main SCSS file and all imported partials into a single CSS file.
Command: npm run build

Project Structure
scss-component-library/
│
├── index.html
├── scss/
│   ├── abstracts/
│   ├── base/
│   ├── components/
│   ├── layout/
│   └── main.scss
│
├── css/
│   └── style.css
│
├── package.json
├── package-lock.json
└── README.md

How to Run the Project
Open the project folder in a terminal.
Install dependencies:
npm install
Compile SCSS into CSS:
npm run build
Open index.html in Google Chrome.
To automatically compile changes, run:
npm run watch

Expected Output
The website displays a collection of reusable UI components with consistent colors, 
spacing, typography and styling. The components are organized into SCSS partials and compiled into a single CSS stylesheet.
