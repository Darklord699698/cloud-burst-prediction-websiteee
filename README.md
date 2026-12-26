<div align="center">

# ⛈️ Cloudburst Prediction & WeatherApp

A full-stack weather monitoring and cloudburst risk forecasting web application powered by **OpenWeather** and **Unsplash**—featuring real-time air quality metrics, interactive precipitation charts, global city comparisons, and smart weather alerts.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Render-2563EB?style=for-the-badge&logo=render&logoColor=white)](https://cloud-burst-prediction-websiteee.onrender.com/)
[![Data Source](https://img.shields.io/badge/Data-OpenWeather-EB6E4B?style=for-the-badge)]()
[![Images](https://img.shields.io/badge/Images-Unsplash-111111?style=for-the-badge&logo=unsplash&logoColor=white)]()
[![Version](https://img.shields.io/badge/Version-1.0.0-success?style=for-the-badge)]()

</div>

---

## 🌐 Live Demo

* 🚀 **Deployed App:** <https://cloud-burst-prediction-websiteee.onrender.com/>

---

## ✨ Features

### 🏠 Home Dashboard
* **🔍 Global City Search:** Search any city worldwide (e.g., Tokyo, Mumbai, Paris) with live updates and an image carousel for the active location.
* **🌫️ Air Quality Index (AQI) Sidebar:** Displays personalized greeting, location AQI score with status badge (*Moderate*, etc.), and detailed pollutant breakdown (**PM2.5**, **PM10**, **SO₂**, **NO₂**, **O₃**, **CO**).
* **🌤️ Current Weather & 3-Day Forecast:** Live cards for **Temperature**, **Humidity**, **Wind Speed**, **Sunrise**, and **Sunset**, plus a quick 3-day outlook.
* **📈 Interactive Charts:** Real-time **Chances of Raining (%)** chart and **Temperature Timeline** graph.
* **🔔 Smart Notifications:** Live weather update feed in the top-right bell dropdown with timestamps and one-click clear/dismiss actions.

### ⛈️ Cloudburst Forecast (`/forecast`)
* **⚠️ Cloudburst Risk Meter:** Calculates and displays city-specific cloudburst risk percentage.
* **🕒 Interval Breakdown:** Detailed 3-hour forecast blocks with temperature, humidity, and precipitation (`mm`).
* **📉 Temperature Trend:** Visual trend chart for upcoming intervals.

### 📍 Locations & Favorites (`/location`)
* **🌍 Explore Cities:** Searchable cards featuring city imagery (e.g., *New York, US*, *Tokyo, JP*, *Paris, FR*), live weather stats, and city summaries.
* **⭐ Bookmarking:** Save favorite cities directly from location cards for quick access.

### 📊 Analytics & Comparison (`/analytics`)
* **📊 Past Searches Comparison:** Grouped bar chart comparing **Humidity (%)**, **Temperature (°F)**, and **Wind Speed (m/s)** across previously searched cities.
* **⭐ Favorites Grid:** Side-by-side weather snapshot of bookmarked cities.
* **🔬 Near-Term City View:** Detailed metrics (*Feels Like*, *Pressure*, *Visibility*, *Wind Direction*) paired with a dual-line **Temperature & Precipitation** chart.

### 📅 Calendar (`/calendar`)
* **🗓️ Event Planner:** Interactive monthly calendar with date selection and **+ Add Event** functionality to track weather-related reminders or plans.

### ⚙️ Settings (`/settings`)
* **🌙 Dark Mode Toggle**
* **🌡️ Temperature Unit Switcher** (`°F` / `°C`)
* **🔔 Notification Preferences**
* **♻️ Reset App Data**

---

## 🚀 Getting Started

To run this project locally:

```bash
git clone <your-repo-url>
cd <your-project-folder>
npm install
npm start
```

> **💡 Note:** Configure your **OpenWeather** and **Unsplash** API keys in a `.env` file before starting the app.

---

## 👤 Author

**Ujjwal Tomar**  
GitHub: [@Darklord699698](https://github.com/Darklord699698)