# cloud svg

This is an SVG (Scalable Vector Graphics) code for a simple cloud icon. It's a black outline (stroke) drawing of a fluffy cloud, commonly used in weather apps, icons for cloudy conditions, or general cloud representations (like cloud storage or sky elements).
The design features a classic puffy cloud shape with rounded bumps on the bottom and a flatter top, made with a single curved path—no fill color, just a thick black line with rounded ends and joins.

```svg
<svg width="120px" height="120px" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
  <defs>
    <symbol id="cloud-flatten">
      <path d="M3 13.6493C3 16.6044 5.41766 19 8.4 19L16.5 19C18.9853 19 21 16.9839 21 14.4969C21 12.6503 19.8893 10.9449 18.3 10.25C18.1317 7.32251 15.684 5 12.6893 5C10.3514 5 8.34694 6.48637 7.5 8.5C4.8 8.9375 3 11.2001 3 13.6493Z" stroke="#000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </symbol>
  </defs>
  <use xlink:href="#cloud-flatten" />
</svg>
```