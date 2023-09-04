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
1 .section__descriptions{
2    display: grid;
3    grid-template-columns: repeat(3, 1fr);
4    gap: 2.5rem;
5 }

7 .card{
8    display: flex;
9    flex-direction: column;
10    align-items: center;
11    justify-content: space-between;
12    background-color: var(--section-overlay);

14    padding: 1rem;
15    border-radius: 0.4rem;
16 }

18 .description__card-icon{
19    width: 100%;
20    display: flex;
21    flex-direction: row;
22    align-items: center;
23    justify-content: center;
24    gap: 5px;
25    margin-bottom: 12px;
26 }

28 .description__card-icon>small{
29    text-transform: capitalize;
30 }

32 @media screen and (max-width: 1024px){
33    .section__descriptions{
34        grid-template-columns: 1fr 1fr;
35  }
36 }
```