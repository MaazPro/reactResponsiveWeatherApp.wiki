* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :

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