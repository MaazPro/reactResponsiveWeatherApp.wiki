* Line 1: This line imports the React library, which is necessary for building React components and applications.
* Line 2: This line imports a CSS file named "description.css" to apply styles to the React components defined in the current file.
* Line 3: These lines import specific icons (arrow-up, arrow-down, and wind) from the "react-icons/fa" library. These icons are later used as components within the React application.
* Line 4: This line imports the "BiHappy" icon from the "react-icons/bi" library. It is used as a component in the React application.
* Line 5: These lines import specific icons (compress and outline water drop) from the "react-icons/md" library. These icons are imported as components for use in the React application.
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
1 import React from 'react'
2 import "./description.css";
3 import {FaArrowUp,FaArrowDown,FaWind} from "react-icons/fa";
4 import {BiHappy} from "react-icons/bi";
5 import {MdCompress, MdOutlineWaterDrop} from "react-icons/md";

7 const Descriptions = ({weather}, units) => {
8    const tempUnit = units === 'metric'? '°C' :'°F'
9    const windUnit = units === 'metric'? 'm/s' :'m/h'

10    const cards = [
11        {
12            id: 1,
13            icon: <FaArrowDown />,
14            title:"min",
15            data: weather.temp_min.toFixed(),
16            unit: tempUnit
17        },
18        {
19            id: 2,
20            icon: <FaArrowUp />,
21            title:"max",
22            data: weather.temp_max.toFixed(),
23            unit: tempUnit
24        },
25        {
26            id: 3,
27            icon: <BiHappy />,
28            title:"feels like",
29            data: weather.feels_like.toFixed(),
30            unit: tempUnit
31        },
32        {
33            id: 4,
34            icon: <MdCompress />,
35            title:"pressure",
36            data: weather.pressure,
37            unit: "hPa"
38        },
39        {
40            id: 5,
41            icon: <MdOutlineWaterDrop />,
42            title:"feels like",
43            data: weather.humidity,
44            unit: "%"
45        },
46        {
47            id: 6,
48            icon: <FaWind />,
49            title:"wind speed",
50            data: weather.speed.toFixed(),
51            unit: windUnit
52        }
53    ];
54  return (
55    <div className='section section__descriptions'>
56        {
57            cards.map(({id, icon, title, data, unit})=>(
58                <div key={id} className='card'>
59                    <div className='description__card-icon'>
60                        {icon}
61                        <small>{title}</small>
62                    </div>
63                    <h2>{`${data} ${unit}`}</h2>
64                </div>
65            ))}
66    </div>
67  )
68 }
69 export default Descriptions
```
