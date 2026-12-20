# Weather API

A small backend REST API, built with Python and Flask, that returns current weather data for a location using the OpenWeatherMap API. It can be tested in a browser or with an API client such as Postman.

## Features

- Single endpoint: `GET /weather?location=<city>`
- Returns JSON with the location name, weather description, temperature and humidity
- Returns a `400` error when no location is provided, and passes through the upstream error status and message when OpenWeatherMap rejects a request

## Tech Stack

- Python
- Flask
- Requests
- OpenWeatherMap API
- Postman (for testing)

## Getting Started

```bash
git clone https://github.com/sumeetpatil01/weatherapi.git
cd weatherapi
pip install flask requests
python weatherapi.py
```

Set `API_KEY` in `weatherapi.py` to your own OpenWeatherMap API key before running.

The server starts at `http://127.0.0.1:5000`. The base URL itself returns a 404; append the endpoint and a city name:

```text
http://127.0.0.1:5000/weather?location=bengaluru
```

You will get a JSON response like:

```json
{
  "location": "Bengaluru",
  "weather": "<description>",
  "temperature": 0.0,
  "humidity": 0
}
```

No units parameter is set in the request, so temperature is returned exactly as OpenWeatherMap provides it. Try other city names, or copy the URL into Postman to test the API there. Keep the script running while you make requests.

## Screenshots

![Opening the base URL](https://github.com/sumeetpatil01/weatherapi/assets/136491586/0a58cba8-2a7a-42bf-9216-41071c217d47)

![Adding the API endpoint](https://github.com/sumeetpatil01/weatherapi/assets/136491586/929c31f4-5827-4aad-9a76-f2793c35dd43)

![JSON output](https://github.com/sumeetpatil01/weatherapi/assets/136491586/ca887624-ec07-45ce-99e9-a95be460a1b7)

![Testing with Postman](https://github.com/sumeetpatil01/weatherapi/assets/136491586/7589e77e-5f80-4c67-8100-db86ff51f98d)

## Author

**Sumeet Patil**

- GitHub: https://github.com/sumeetpatil01
- LinkedIn: https://www.linkedin.com/in/sumeet-patil-2b70bb227
- LeetCode: https://leetcode.com/u/sumeetpatil01/
- Portfolio: https://main--sumeetpatil-portfolio.netlify.app
