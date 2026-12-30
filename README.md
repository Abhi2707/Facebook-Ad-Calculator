# Facebook Ad Calculator

React calculator that estimates Facebook ad results from an industry, monthly budget and lead value.

**Demo:** https://facebook-ad-calculator.web.app/

## Features

- Choose an industry category
- Enter a monthly ad budget and lead value
- See estimates for daily spend, cost per click, click-through rate, visits, cost per lead and potential monthly return

> The figures are for demonstration only. Several formulas use fixed values, so do not plan a real ad budget with them.

## Tech stack

React (Create React App), Material UI, Axios, React Context

## Getting started

You need [Node.js](https://nodejs.org/) with npm or Yarn.

```bash
git clone <repository-url>
cd <repository-folder>
npm install
npm start
```

The app opens at http://localhost:3000.

| Command | What it does |
|---|---|
| `npm start` | Runs the app in development mode |
| `npm test` | Runs the test runner |
| `npm run build` | Creates a production build in `build/` |

## Data source

Categories are loaded from `https://facebook-backend-ads.herokuapp.com/api/categories`, which is set in `src/Components/SelectCategory.js`. That server is not part of this repository. If it is offline, no categories will load and you will need to point the app to another API.

## Project structure

```text
src/
├── Context.js                  # Shared calculator values
└── Components/
    ├── LandingPage.js
    ├── CalculatorForm.js       # Inputs
    ├── SelectCategory.js       # Category list from the API
    └── EstimatesForm.js        # Results
```
