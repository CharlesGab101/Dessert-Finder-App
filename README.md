
# Dessert Finder

Dessert Finder is a full-stack app for discovering dessert restaurants and sweet spots in your area. It uses a React frontend with user login, saved favorites, and custom ratings, backed by an Express server that fetches dessert results from the Yelp API.

## Features

- Search for dessert businesses by location and category
- Browse restaurant details with ratings, price, and contact info
- Save favorite dessert restaurants locally
- Rate restaurants and track average user ratings
- Simple username/password login and registration stored in browser localStorage

## Technology

- Frontend: React, React Bootstrap, Axios
- Backend: Express, Axios, Yelp API
- Data persistence: browser localStorage for user accounts and saved favorites

## Setup

1. Create a `.env` file in `server/` with `YELP_API_KEY`.
2. Install dependencies in both `client/` and `server/`.
3. Run the backend server and frontend app concurrently.

> Note: This project is designed as a local development demo and uses Yelp API search results for dessert businesses.
