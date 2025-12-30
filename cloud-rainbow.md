

# Cloud Rainbow
This SVG depicts a **cloud with rainbow** or **rainbow after rain** weather icon, commonly used to represent showers ending with a rainbow, clearing skies after precipitation, or "rain followed by rainbow" conditions .

### Description
- The fluffy cloud shape (sharing the consistent base geometry from the weather series like `#cloud-flatten` , `#small-cloud` [[doc_1 context]], `#cloud-bottom-cover` from rain variants ) represents post-rain clearing conditions .
- The **four concentric curved lines** emerging from behind the cloud on the left (`M21 9C19.3529 9...`, `M21 6C18.5797 6...`, `M21 3C17.1326 3...`, `M11.77 8.01376C9.72698 8...`) are stylized **rainbow arcs** (decreasing radius semi-circles opening upward, matching pure rainbow  but positioned behind cloud) representing multicolored bands peeking out post-rain .

This minimalist line-style design symbolizes the classic "rainbow after the storm" — often indicating improving weather, positioned as the **positive counterpart** to rain icons in the series .

### Common Uses
- In weather apps and forecasts: Indicates light showers clearing to reveal a rainbow, or partly cloudy with possible rainbow (pairs with rain , heavy rain variants) .
- Popular in icon sets for positive/post-rain conditions (distinct from pure rain icons , cloud moon nighttime , or upload/download ) .
- Metaphorically used for optimism ("silver lining" or "rainbow after rain") beyond weather contexts .

This SVG fits perfectly into the weather icon series — same **cloud foundation** as cloud , rain variants, cloud moon , now with **rainbow arcs** for that post-rain glow! 

### Keywords
**cloud rainbow**, **rainbow after rain**, **clearing showers**, **post-rain rainbow**, **weather improvement**, **hope symbol** 

```svg
<svg width="120px" height="120px" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
  <defs>
    <!-- Median-sized cloud for rainbow positioning  -->
    <symbol id="median-cloud">
      <path d="M11.77 8.01376C9.72698 8.16181 8.00348 9.48869 7.25 11.25C4.7 11.6562 3 13.7572 3 16.0315C3 18.7755 5.28335 21 8.1 21L15.75 21C18.0972 21 20 19.1279 20 16.8185C20 15.1039 18.951 13.5202 17.45 12.875C17.4116 12.2181 17.2475 11.5941 16.9808 11.0253" stroke="#000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </symbol>

<!-- Rainbow arcs (matches standalone rainbow ) -->
    <symbol id="rainbow-part">
      <path d="M21 9C19.3529 9 17.8917 9.79647 16.9808 11.0253M21 6C18.5797 6 16.4104 7.07479 14.9434 8.77313M21 3C17.1326 3 13.7313 4.99586 11.77 8.01376M11.77 8.01376C11.8958 8.00465 12.0229 8 12.151 8C13.1755 8 14.1323 8.28298 14.9434 8.77313M14.9434 8.77313C15.8305 9.30914 16.5435 10.0929 16.9808 11.0253" stroke="#000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </symbol>

<!-- Composite cloud rainbow symbol  -->
    <symbol id="cloud-rainbow">
      <use xlink:href="#rainbow-part"/>
      <use xlink:href="#median-cloud"/>
    </symbol>
  </defs>
  <use xlink:href="#cloud-rainbow"/>
</svg>
```

### flatten version of Cloud Rainbow SVG
```svg
<svg width="120px" height="120px" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
  <defs>
    <symbol id="cloud-rainbow-flatten">
      <path d="M21 9C19.3529 9 17.8917 9.79647 16.9808 11.0253M21 6C18.5797 6 16.4104 7.07479 14.9434 8.77313M21 3C17.1326 3 13.7313 4.99586 11.77 8.01376M11.77 8.01376C11.8958 8.00465 12.0229 8 12.151 8C13.1755 8 14.1323 8.28298 14.9434 8.77313M14.9434 8.77313C15.8305 9.30914 16.5435 10.0929 16.9808 11.0253M11.77 8.01376C9.72698 8.16181 8.00348 9.48869 7.25 11.25C4.7 11.6562 3 13.7572 3 16.0315C3 18.7755 5.28335 21 8.1 21L15.75 21C18.0972 21 20 19.1279 20 16.8185C20 15.1039 18.951 13.5202 17.45 12.875C17.4116 12.2181 17.2475 11.5941 16.9808 11.0253" stroke="#000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </symbol>
  </defs>
  <use xlink:href="#cloud-rainbow-flatten"/>
</svg>
```