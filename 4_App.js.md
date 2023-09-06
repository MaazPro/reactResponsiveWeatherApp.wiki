* Line 1: This line imports the useEffect and useState hooks from the React library, allowing you to manage state and side effects in functional components.

* Line 2-3: These lines import images (coldWeather.jpg and sunnyWeather.jpg) as variables, which can be used as background images in your React component. 

* Line 4:  This line imports the Descriptions component from the ./components/Descriptions module, allowing you to use it in your code. 

* Line 5: This line imports a function named `getFormattedWeatherData` from the `./weatherService` module, which is used to format weather data for display in the component.

* Line 6-10: This code defines a React functional component named App. Inside the component, it initializes several state variables using the useState hook, including city, weather, units, and bg.

* Line 11-14: It utilizes the useEffect hook to fetch weather data and set the background image based on the selected city and temperature unit (units) when the component mounts and whenever units or city changes. Inside the useEffect, it defines an asynchronous function fetchWeatherData that fetches weather data using the getFormattedWeatherData function and updates the weather state with the fetched data.

* Line 16-18: It sets the background image (bg) based on the temperature threshold (20°C for metric, 60°F for imperial units) to either coldBg or hotBg.

* Line 21: Calls the `fetchWeatherData()`.

* Line 23-30: The handleUnitsClicked function is defined to toggle between Celsius (°C) and Fahrenheit (°F) when the user clicks a button for unit conversion.

* Line 32-36: The enterKeyPressed function is used to update the city state when the user presses the Enter key after entering a city name in an input field. 

* Line 38: Returns a JSX structure, which represents the UI of the `App()`component.

* Line 39: The outer div has the class name "App" and sets its background image dynamically based on the bg state.

* Line 40: Inside the `App` div, there's another div with the class `overlay`, used for styling purposes.

* Line 42: It conditionally renders content based on the weather state. If weather is truthy (not null), it displays the content within a container.

* Line 44-47: Inside the "section__inputs" div, there's an input field for entering a city name and a button to toggle between Celsius and Fahrenheit.

* Line 48-58: In the "section__temperature" div, it displays the city name, weather icon, description, and temperature. The temperature value is formatted based on the selected unit.

* Line 60:  It includes the Descriptions component and passes the weather and units props to it.

* Line 68: It exports the App page.

```javascript
1 import { useEffect, useState } from 'react';
2 import coldBg from './assets/coldWeather.jpg'
3 import hotBg from './assets/sunnyWeather.jpg'
4 import Descriptions from './components/Descriptions';
5 import { getFormattedWeatherData } from './weatherService';
6 function App() {
7  const [city, setCity] =useState("Paris");
8  const [weather, setWeather] =useState(null);
9  const [units, setUnits] = useState("metric");
10  const [bg, setBg] = useState(coldBg)
11  useEffect(()=>{
12    const fetchWeatherData = async ()=> {
13      const data = await getFormattedWeatherData(city, units);
14      setWeather(data);

16      const threshold = units === "metrics" ?20 : 60;
17      if(data.temp <= threshold) setBg(coldBg)
18      else setBg(hotBg);
19    };

21    fetchWeatherData();
22  },[units,city])
23  const handleUnitsClicked = (e)=>{
24    const button = e.currentTarget;
25    const currentUnit = button.innerText.slice(1);
    
27    const isCelsius = currentUnit === "C";
28    button.innerText = isCelsius ? "°F" : "°C";
29    setUnits(isCelsius ? "metric" : "imperial");
30  };

32  const enterKeyPressed = (e)=>{
33    if(e.keyCode === 13){
34      setCity(e.currentTarget.value);
35      e.currentTarget.blur();
36    }
37  }
38  return (
39    <div className="App" style={{backgroundImage: `url(${bg})`}}>
40      <div className='overlay'>
41        {
42          weather && (
43            <div className='container'>
44          <div className='section section__inputs'>
45            <input onKeyDown={enterKeyPressed} type='text' placeholder='Enter city...' />
46            <button onClick={(e)=> handleUnitsClicked(e)}>°F</button>
47          </div>
          
48          <div className='section section__temperature'>
49              <div className='icon'></div>
50              <h3>{`${weather.name}, ${weather.country}`}</h3>
51              <img src={weather.iconURL} alt='Weather icon'/>
52              <h3>{weather.description}</h3>
53            <div className='temperature'>
54              <h1>{`${weather.temp.toFixed()}°${
55                units=== "metric" ? "C" : "F"
56              }`}</h1>
57            </div>
58          </div>
59          {/* bottom description */}
60          <Descriptions weather={weather} units={units} />
61        </div>
62          )
63        }
64      </div>      
65    </div>
66  );
67 }
68 export default App;

```