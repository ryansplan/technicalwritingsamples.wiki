<details>

<summary> <b> Introduction  (click to expand/collapse) </b> </summary> 

### Access Current Weather API Overview

The Access Current Weather API provides current weather forecast data for your zip code. Data frequently updates every 10-minutes based on global and local weather models, satellites, radars, and a vast network of weather stations.

Obtain current weather forecasts through APIs (various limits on requests and minutes). 

Use the Access Current Weather API in a wide range of cases such as business users who monitor weather for critical business functions across the world, and individual users who track the weather in their zip code for various reasons.

The Access Current Weather API is for users who monitor weather events and make decisions based on weather input. The Access Current Weather API provides fast and accurate current weather forecasts for your zip code. 

Access Current Weather API delivers fast weather information necessary for decision-making for any location on the globe, and the API key (APPID) is all you need to make API requests for your zip code. 

> 📝 **Note:** An API key is a long string that includes the request URL or request header. The API key identifies the person making the API request (authenticating you to use the API)
<br>

</details>

<details>

<summary> <b> Getting Started (click to expand/collapse) </b> </summary> 

### Sign Up for API Key

1. Sign up for an account on the “Access Current Weather API” website to get an API key. Once you sign up using your email, a confirmation email is sent to your email.
1. Confirm your account through your email. 
1. Proceed to the **Authentication** section. 
1. Generate an API key. <br><br> 

</details>

<details>

<summary> <b> Authentication (click to expand/collapse) </b> </summary>

### How to get API Keys

1. Log in to your account. 
1. Click the **API Keys** tab on your profile.
1. Click the **Generate** button on the "API Keys" profile. You API key generates. Generate as many API keys as you’d like. You can also name them individually.

Access Current Weather API collects and processes weather data from different sources such as global and local weather models, satellites, radars, and a vast network of weather stations. Data is available in JSON, XML, or HTML format.

### Example of API Request

#### API Request URL

    https://api.openweathermap.org/data/2.5/weather?zip={ZIPCODE}&units=imperial&appid={API KEY}


#### Parameters

|**Query Parameter**  |**Description**   |
|:---:|:---|
|appid |Your unique API key (you can always find it on your account page under the "API key" tab).|

#### Example of API Request

    https://api.openweathermap.org/data/2.5/weather?zip=48167&units=imperial&appid=4772d8758387157f571ccc622aa96e4c

### When you exceed the API Request limit

Access Current Weather API counts requests made with all API keys assigned to your account. If you reach the API request limit, in order to avoid service interruption, an automatic notification will be sent to your email, suggesting to switch to a paid subscription plan. If we don’t hear back from you, your API key will be suspended. You will still be able to resume your subscription by contacting our [customer support team](mailto:fakeemail@email.com).

### Response from API when your account is suspended:

```json
{

"cod": 429,
"message": "Your account is temporarily suspended due to exceeding request limitation (no more than 60). 
Please contact customer support."
    
}

```

It is recommended to make API requests no more than once every 10-minutes for each location by zip code. Access Current Weather API updates once every 10-minutes. <br><br>

</details>

<details>

<summary> <b> Authorization (click to expand/collapse) </b> </summary> <br>
Please use your API key in every API request you make. Access Current Weather API processes API requests only with an API key included. API keys are found on your profile under the "API Key" tab. <br><br> 

</details>

<details>

<summary> <b> Status and Error Codes (click to expand/collapse) </b> </summary> <br>

The status and error codes, which refer to a code number in the response header that indicates the general classification of the response for the Access Current Weather API, include the following: 

|**Status Code**  |**Description**   |
|:---:|:---|
|200   |Successful|
|404 |Not Found | 

<br>

</details>

<details>

<summary> <b> Rate Limiting and Threshold (click to expand/collapse) </b> </summary> <br>

The rate limit you can call the weather endpoint for your zip code is 60 calls per minute.

|**Limit**  |**Description**   |
|:---:|:---|
|60   |60 calls per minute|

<br>

</details>

<details>

<summary> <b> Quick Reference Guide (click to expand/collapse) </b> </summary> 

### Resource
Weather forecasts predict conditions of our atmosphere for a given location and time. Use the Current OpenWeatherMap API to see the current wind and temperature forecast for Northville, MI.

### Endpoints and Methods   

    GET /weather

Gets the current weather for zip code 48167 in imperial units.

### Parameters

|**Query Parameter**  |**Description**   |
|:---:|:---|
|zip   |City zip code.|
|units |Units of measurement. <br> “standard”, “metric”, and “imperial” units are available.| 
|appid |Your unique API key (you can always find it on your account page under the ["API key" tab](https://home.openweathermap.org/api_keys).|
 
### Sample Request

    GET https://api.openweathermap.org/data/2.5/weather?zip=48167&units=imperial&appid=4772d8758387157f571ccc622aa96e4c

### Sample Response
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
<br>

</details>

<details>

<summary> <b> API Glossary (click to expand/collapse) </b> </summary> <br> 

|**Term**  |**Definition**   |
|:---:|:---|
|API Key   |An API key is a long string that includes the request URL or request header. The API key identifies the person making the API request (authenticating you to use the API).|

</details>










