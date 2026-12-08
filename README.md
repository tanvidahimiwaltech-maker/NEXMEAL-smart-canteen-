# NEXMEAL – Smart Canteen & Food-Waste Management

**Smarter Plates. Greener Planet.**

NEXMEAL is a web platform for college canteens and hostel messes. It helps
students reserve or skip meals, helps managers cook the right amount of food,
and routes safe surplus food to verified NGOs.

🔗 Live demo: https://YOUR-USERNAME.github.io/nexmeal/

## The problem
- Canteens cook too much (waste) or too little (hungry students).
- Managers have no reliable way to estimate daily demand.
- Students don't know the menu in advance and queue for long.
- Surplus food is thrown away instead of being donated.
- There is no digital record of food prepared, served and wasted.

## The solution
| Feature | What it does |
|---|---|
| Meal reservations | Students tap "I'm Eating" or "I'm Skipping" before the booking closes |
| Demand forecasting | Predicts portions per meal from past consumption and reservations |
| Manager dashboard | Menu control, food records, inventory, reports, feedback analysis |
| Food Rescue | Managers list surplus food with allergens and a safe-holding deadline; NGOs request it |
| Impact dashboard | Meals saved, waste prevented, meals donated, money saved (labelled estimates) |
| PLATE AI | Rule-based chatbot that answers from the site's data |
| Crowd estimate | Low / Moderate / High estimate per meal |

## User roles
- **Student:** reserve or skip meals, rate food, report hygiene issues, vote on dishes
- **Canteen manager:** manage menu, log records, track inventory, list surplus food, export reports
- **NGO partner:** view and request available food, confirm collection

## How the forecast works
Prediction = 60% weighted same-weekday average (last 4 weeks) + 40% exponential
moving average, never lower than confirmed "I'm Eating" reservations. A safety
buffer of half a standard deviation gives the recommended quantity. Accuracy is
backtested on the last 7 days and shown on the Smart Prediction page.
Predictions are labelled "Estimate" until enough history exists.

## Tech stack
HTML5, CSS3, vanilla JavaScript, SVG charts, browser localStorage, Google Fonts.
No build step and no dependencies.

## Project structure
index.html   page shell
style.css    styling and colour palette
app.js       application logic
assets/      logo images

## Run locally
Open `index.html` in a browser.

## Demo logins (password: demo123)
- student@nexmeal.demo
- manager@nexmeal.demo
- ngo@nexmeal.demo

Manager sign-up code: `NEXADMIN`

## Current limitations
- Data is stored in each browser, so it is not shared between devices.
- PLATE AI is rule-based; no external AI API is connected.
- Passwords are hashed in the browser, which is demo-grade security only.
- No food photo upload, PDF export, or weather/event inputs yet.
- Impact figures use stated assumptions (350 g per portion, ₹40 per portion,
  18% baseline over-preparation).

## Future scope
Supabase backend for shared data and secure login, food photo upload, PDF
reports, weather and event-based forecasting, SMS/email alerts, an installable
mobile app (PWA), and an AI-API-powered assistant.

## Developed by
**TANVI VIJAY DAHIMIWAL**
