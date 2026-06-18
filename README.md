# Vacancy API Analytics Lab

Educational Python project for learning how to work with official job board APIs and build labour market analytics.

## Goal

This project is a personal educational lab for testing official vacancy APIs.

Planned API sources:

- HeadHunter API
- Adzuna API
- InfoJobs API

The project is intended for learning, research, and labour market analytics. It is not intended for spam, scraping, automated applications, or redistribution of personal data.

## Planned stages

### v0.1 — HeadHunter API

- request public vacancies from HH API
- normalize vacancy data
- save results to JSON and CSV
- show a short terminal summary

### v0.2 — Adzuna Spain API

- request vacancies in Spain
- test searches for Barcelona
- normalize Adzuna vacancy data

### v0.3 — InfoJobs API

- register developer application
- test official InfoJobs API access
- request vacancies from Spain / Barcelona

### v0.4 — Historical snapshots

- save repeated API results
- detect new, changed, and disappeared vacancies
- prepare basic labour market analytics

### v0.5 — Telegram interface

- create a personal Telegram bot
- request vacancy summaries from a phone
- show saved analytics and new vacancies

## Example API requests

HeadHunter public vacancies test:

https://api.hh.ru/vacancies?text=директор%20по%20развитию&area=2&per_page=5

Adzuna Spain vacancies test:

https://api.adzuna.com/v1/api/jobs/es/search/1?app_id=YOUR_APP_ID&app_key=YOUR_APP_KEY&results_per_page=10&what=digital%20marketing&where=Barcelona&content-type=application/json

## Security rules

Never commit secrets to GitHub.

Do not publish:

- API keys
- client secrets
- access tokens
- .env files
- private exports
- personal data

Use .env.example for templates only.
