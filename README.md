# Weather App

A weather web app that fetches and displays real-time weather data using the OpenWeatherMap API. Search any city and get current conditions plus a 5-day forecast.

## What's in it

- Current weather — temperature, feels like, high/low, description
- Humidity with comfort level label, wind speed and direction, visibility, pressure
- Sunrise and sunset times adjusted to the searched city's local timezone
- 5-day forecast showing daily high/low and conditions
- Error handling for invalid city names and bad API keys

## Setup

This app requires a free OpenWeatherMap API key.

1. Sign up at [openweathermap.org](https://openweathermap.org/api) — the free tier covers everything this app uses
2. Open `index.html` in a browser
3. Paste your API key into the field at the top
4. Search any city

The key is only stored in the input field — nothing is sent anywhere except OpenWeatherMap's API.

## API used

[OpenWeatherMap Current Weather API](https://openweathermap.org/current) and [5 Day Forecast API](https://openweathermap.org/forecast5) — both on the free tier.

## Tech

HTML · CSS · JavaScript · OpenWeatherMap REST API (no additional dependencies)

## Live demo

## Running locally

Open `index.html` in a browser, add your API key and search a city.

---

Made by [Aditya Srivastava](https://github.com/adi-codeartist001)
