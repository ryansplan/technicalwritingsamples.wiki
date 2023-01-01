# Current OpenWeatherMap

## Resource
Weather forecasts predict conditions of our atmosphere for a given location and time. Use the Current OpenWeatherMap API to see the current wind and temperature forecast for Northville, MI.

## Endpoints and Methods   

    GET api.openweathermap.org

Gets the current weather for zip code 48167 in imperial units.

## Parameters

|**Query Parameter**  |**Description**   |
|:---:|:---|
|zip   |City zip code.|
|units |Units of measurement. <br> “standard”, “metric”, and “imperial” units are available.| 
|appid |Your unique API key (you can always find it on your account page under the ["API key" tab](https://home.openweathermap.org/api_keys).|
 
## Sample Request

    GET https://api.openweathermap.org/data/2.5/weather?zip=48167&units=imperial&appid=4772d8758387157f571ccc622aa96e4c

## Sample Response
```json
{
    "coord": {
        "lon": -83.4794,
        "lat": 42.4262
    },
    "weather": [
        {
            "id": 804,
            "main": "Clouds",
            "description": "overcast clouds",
            "icon": "04n"
        }
    ],
    "base": "stations",
    "main": {
        "temp": 29.08,
        "feels_like": 29.08,
        "temp_min": 26.1,
        "temp_max": 31.32,
        "pressure": 1023,
        "humidity": 72
    },
    "visibility": 10000,
    "wind": {
        "speed": 1.01,
        "deg": 149,
        "gust": 1.99
    },
    "clouds": {
        "all": 100
    },
    "dt": 1671661507,
    "sys": {
        "type": 2,
        "id": 2009848,
        "country": "US",
        "sunrise": 1671627604,
        "sunset": 1671660237
    },
    "timezone": -18000,
    "id": 0,
    "name": "Northville",
    "cod": 200
}

```

## Status and Error Codes

|**Status Code**  |**Description**   |
|:---:|:---|
|200   |Successful|
|201 |Created| 
|202 |Accepted (Request accepted, and queued for execution) |
|400 |Bad Request (Error in Client) | 
|401 |Authentication Failure |
|403 |Forbidden | 
|404 |Resource Not Found |
|405 |Method Not Allowed | 
|409 |Conflict |
|412 |Precondition Failed | 
|413 |Request Entity Too Large |
|500 |Internal Server Error (Error in Server) | 
|501 |Not Implemented |
|503 |Service Not Available |