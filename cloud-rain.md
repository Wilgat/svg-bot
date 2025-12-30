# cloud rain svg
This SVG depicts a **heavy rain** or **downpour/showers** weather icon, another variant in the common cloud-with-rain series, typically used to represent intense or heavy rainfall.

### Description
- The fluffy cloud shape (consistent with the base in your previous cloud icons, like the thunderstorm, fog, and other rain ones).
- The four long vertical downward lines below the cloud are stylized **heavy raindrops** (longer and straighter than in lighter rain versions, suggesting a stronger, more direct downpour).

This style often differentiates **heavy rain** from light/moderate rain (which uses shorter or fewer drops) or slanted drops (for wind-driven showers).

### Common Uses
- In weather apps and forecasts: Indicates heavy rain, downpours, or significant precipitation.
- Similar to heavy variants of the cloud with rain emoji 🌧️ or dedicated heavy shower symbols.
- Popular in line-icon sets for escalating rain intensity.

This SVG continues the weather icon theme you've been sharing — same cloud foundation, just emphasizing heavier straight-down rain this time!

```svg
<svg width="120px" height="120px" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
  <defs>
    <!-- Cloud base for heavy vertical rain  -->
    <symbol id="cloud-bottom-cover">
      <path d="M4 14.7519C3.37037 13.8768 3 12.8059 3 11.6493C3 9.20008 4.8 6.9375 7.5 6.5C8.34694 4.48637 10.3514 3 12.6893 3C15.684 3 18.1317 5.32251 18.3 8.25C19.8893 8.94488 21 10.6503 21 12.4969C21 13.4232 20.7205 14.2842 20.2413 15" stroke="#000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </symbol>

<!-- Four long vertical drops for heavy straight rain  -->
    <symbol id="long-vertical-raindrops">
      <path d="M16 13V20M12 14V21M8 13V20" stroke="#000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </symbol>

<!-- Composite heavy rain symbol  -->
    <symbol id="cloud-rain">
      <use xlink:href="#cloud-bottom-cover"/>
      <use xlink:href="#long-vertical-raindrops"/>
    </symbol>
  </defs>
  <use xlink:href="#cloud-rain"/>
</svg>
```

### flatten version of cloud-rain
```svg
<svg width="120px" height="120px" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
  <defs>
    <symbol id="cloud-rain-flatten">
      <path d="M16 13V20M4 14.7519C3.37037 13.8768 3 12.8059 3 11.6493C3 9.20008 4.8 6.9375 7.5 6.5C8.34694 4.48637 10.3514 3 12.6893 3C15.684 3 18.1317 5.32251 18.3 8.25C19.8893 8.94488 21 10.6503 21 12.4969C21 13.4232 20.7205 14.2842 20.2413 15M12 14V21M8 13V20" stroke="#000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </symbol>
  </defs>
  <use xlink:href="#cloud-rain-flatten"/>
</svg>
```