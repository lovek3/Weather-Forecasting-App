Weather App — React Project

A simple weather application built using React. Users can search for any city to get live weather information and toggle the temperature between Celsius (°C) and Fahrenheit (°F).

Features

Search weather by city name

Toggle between Celsius and Fahrenheit

Responsive layout for different screen sizes

Technologies Used

React – for building UI components

Vite – development environment

CSS – styling

OpenWeather API – fetching live weather data

Project Structure
weather-app/
│
├── src/
│   ├── components/
│   │   └── Weather.jsx       # Main weather component
│   ├── assets/               # Weather icons/images
│   ├── Weather.css           # Styling
│   ├── App.jsx               # Root component
│   └── main.jsx              # React entry point
│
├── .env                      # API key
├── package.json
└── README.md

Setup Instructions

Clone the project or download ZIP

git clone https://github.com/lovek3/weather-app.git
cd weather-app


Install dependencies

npm install


Add OpenWeather API key

Create a .env file in the root folder:

VITE_APP_ID=your_api_key_here


Run the project

npm run dev


Open in browser at http://localhost:5173/

Notes

The app uses functional components and React hooks (useState)

No additional libraries are required besides React/Vite

Author

Lovepreet Kaur
This project is built as part of a bootcamp assignment.

Thank you!!