* Line 1: The variable `API_KEY` holds the unique API key used to access data from the third party API.
* Line 3: This is a function that takes an `iconId` as an argument and returns a URL string for fetching a weather icon image. It likely constructs a URL based on the `iconId` provided.
* Line 4-8: This is an asynchronous function that fetches weather data for a given `city` and `units`. Following is the step-by-step breakdown of this function:
  - It takes two parameters: `city` (the city name for which weather data is requested) and `units` (the unit system for temperature, defaulting to "metric").
  - It constructs a URL for the weather data API using the `city` and `units` parameters and an API key (`APPID`).
  - It uses the `fetch` function to send a GET request to the constructed URL to fetch weather data.
  - The first .then() converts the response to JSON format.
  - The second .then() returns the JSON data.
  - The function is marked as async, indicating it returns a promise, and it likely returns the fetched weather data.
* Line 11: This is an object de-structuring statement that extracts properties from the `data` object.
* Line 12:  This extracts the `weather` property from the `data` object. It likely contains information about the current weather conditions.
* Line 13: This extracts the main property from the data object. It contains information related to temperature, pressure, and humidity. `temp`, `feels_like`, `temp_min`, `temp_max`, `pressure`, `humidity`. These properties are further de-structured from the main property. They represent specific weather-related data, such as current temperature, feels-like temperature, minimum and maximum temperatures, atmospheric pressure, and humidity.
* Line 14: This extracts the `wind` property from the `data` object. It contains information about wind-related data. `speed` property is further de-structured from the wind property, representing the wind speed.
* Line 15-16: This property is further de-structured from the `sys` property, representing the country associated with the weather data. 
* Line 17:`name` extracts the name property from the `data` object.
* Line 18: This code de-structures the `description` and `icon` properties from the first element of an array called `weather`, allowing easy access to weather-related information.
* Line 20: Returns the de-structured properties of the `data` object. 
* Line 21: `description` property of the weather object.
* Line 22: This creates an `iconURL` property by calling the `makeIconURL` function with the icon as an argument, generating a URL for a weather `icon` image.
* Line 23: De-structured `icon` property of the weather object.
* Line 24: De-structured `temp` property of the data object.
* Line 25: De-structured `feels_like` property of the data object.
* Line 26: De-structured `temp_min` property of the data object.
* Line 27: De-structured `temp_max` property of the data object.
* Line 28: De-structured `pressure` property of the data object.
* Line 29: De-structured `humidity` property of the data object.
* Line 30: De-structured `speed` property of the data object.
* Line 31: De-structured `country` property of the data object.
* Line 32: De-structured `name` property of the data object.

```javascript
1 const API_KEY= 'c893dea4423c28da57542bf07b0961bb';

3 const makeIconURL = (iconId) => `https://openweathermap.org/img/wn/${iconId}@2x.png`;
4 const getFormattedWeatherData = async (city, units = "metric") =>{
5    const URL= `https://api.openweathermap.org/data/2.5/weather?q=${city}&APPID=c893dea4423c28da57542bf07b0961bb&units=${units}`;
6    const data = await fetch(URL)
7    .then((res)=> res.json())
8    .then((data)=> data)
    
10    // console.log(data);
11    const {
12        weather,
13        main:{temp, feels_like, temp_min, temp_max, pressure, humidity},
14        wind: {speed},
15        sys: {country},
16        name
17    } = data;

18    const {description, icon} = weather[0];

20    return{
21        description,
22        iconURL: makeIconURL(icon),
23        icon,
24        temp,
25        feels_like,
26        temp_min,
27        temp_max,
28        pressure,
29        humidity,
30        speed,
31        country,
32        name
33    }
34 };

36 export {getFormattedWeatherData}
```