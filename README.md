# Account Advisor — Draft Prototype

A lightweight, browser-based account suggestion demo using fictional products and transparent rules. No real bank, customer data, or proprietary product information is included.

## Purpose
Explore how a simple recommendation engine can filter by customer category and rank eligible options by stated preferences. This is an educational prototype, not a production banking system.

## Run locally
Open `index.html` in a modern browser. No installation, server, API, or external dependencies are required.

## Features
- Individual, non-resident, business, and trust/society categories
- Age-group filtering for individuals
- Balance and usage preferences
- Best match and up to three eligible alternatives
- Clear fallback when no exact match exists
- Responsive layout for mobile and desktop

## How recommendations work
Eligibility is filtered first by category and applicable age group. Eligible products are then ranked by usage preference (3 points) and balance preference (2 points). Exact matches rank first. Alternatives never bypass eligibility rules. The sample catalog is embedded in `index.html`.

## Limitations
All account names and rules are fictional. No personal data is collected or stored. Do not use this prototype for real financial decisions. Product rules require independent validation before any real-world use.

## Project status
Early draft. No claims are made about users, downloads, or adoption. Potential future work includes configurable rules, automated tests, accessibility improvements, and documentation.

## Contributing
Suggestions and bug reports are welcome if this repository is published. Use fictional test data only. Do not submit confidential information.

## License
MIT. See LICENSE.
