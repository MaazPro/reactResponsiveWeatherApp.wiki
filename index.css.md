* Line 1: This is a pseudo-class selector that represents the highest-level element in the HTML document, typically referring to the <html> element.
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
```css
1 :root{
2  --section-overlay: rgba(0, 0, 0,0.7);
3  --background-overlay: rgba(0, 0, 0,0.2);
4 }

6 *{
7  margin: 0;
8  padding: 0;
9  box-sizing: border-box;
10  font-family: Verdan, Geneva, Tahoma, sans-serif;
11 }

13 .app{
14  width: 100%;
15  height: 100vh;
16  background-position: center;
17  background-size: cover;
18 }

20 .overlay{
21  width: 100%;
22  height: 100vh;
23  background-color: var(--background-overlay);
24 }

26.container{
27  max-width: 800px;
28  margin: auto;
29  height: 100%;

31  display: flex;
32  align-items: center;
33  justify-content: space-between;
34  flex-direction: column;
35  padding: 1rem;
36 }

38 /* Top */
39 .section{
40  width: 100%;
41  padding: 1rem;
42  border-radius: 0.4rem;
43  color: white;
44 }

46 .section__inputs, .section__temperature{
47  display: flex;
48  align-items: center;
49  justify-content: space-between;
50  background-color: var(--section-overlay);
51 }

53 .section__inputs>input{
54  border: 0.8px solid white;
55  border-radius: 0.4rem;
56  background-color: transparent;
57  color: white;
58  padding: 0.5rem;
59  font-size: 20px;
60  font-weight: 200;
61 }

63 .section__inputs>input:focus{
64  outline: none;
65 }

67 .section__inputs>button{
68  padding: 10px 50px;
69  border: none;
70  border-radius: 0.4rem;
71  font-size: 20px;
72  font-weight: 500;
73  background-color: white;
74 }
75
76 .section__inputs>button:hover{
77  cursor: pointer;
78  background-color: lightgray;
79 }

81 .icon{
82  display: flex;
83  flex-direction: column;
84  align-items: center;
85  justify-content: center;
86 }

88 .icon>h3{
89  font-size: 15px;
90  font-weight: 200;
91  text-transform: capitalize;
92 }

94 .mperature>h1{
95  font-size: 60px;
96 }

```