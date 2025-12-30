# sunrise svg

This SVG depicts a **hazy sunshine** or **dust/haze with sun** weather icon, a minimalist line-style symbol commonly used to represent **hazy or dusty daytime conditions** (sun visible but dimmed/obscured by atmospheric particles like dust, smoke, pollution, or fine haze, leading to reduced visibility and a muted sky).

### Description
- The central circle with radiating rays represents the **sun**.
- The numerous small dots/circles scattered around the sun (at various positions and distances) symbolize **suspended dust particles**, **haze**, or **aerosols** in the air — a standard way to indicate hazy/dusty atmosphere in line-icon sets (distinct from fog (horizontal lines), smoke (wavy lines), or clear sun (no particles)).

This design is often labeled "sun dust" in icon packs to denote **sunny but hazy/dusty** weather, common in dry/arid regions, pollution events, or Saharan dust plumes.

### Common Uses
- In weather apps and forecasts: Indicates hazy sunshine, dust storm potential, poor air quality with visible sun, or reduced visibility due to particulates (e.g., AQI warnings).
- Differs from plain sunny (clear rays) or foggy (lines/clouds) icons.

This SVG fits the atmospheric conditions theme in the weather series in the system docs — great for those dusty, hazy days!

### Keywords
- hazy sun
- sun dust icon
- dust haze weather
- hazy sunshine
- atmospheric particles sun
- dust particles weather
- hazy day icon
- pollution haze sun
- reduced visibility sun
- dusty atmosphere
- air quality haze
- particulate matter sun

```svg
<svg width="120px" height="120px" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M12 10V3M12 3L9 6M12 3L15 6M6 12L5 11M18 12L19 11M3 18H21M5 21H19M7 18C7 15.2386 9.23858 13 12 13C14.7614 13 17 15.2386 17 18" stroke="#000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
</svg>
```

### Arrow Direction Analysis

Using the **Three-Line Convergence Point Analysis** method on the provided SVG path `d="M12 10V3M12 3L9 6M12 3L15 6M6 12L5 11M18 12L19 11M3 18H21M5 21H19M7 18C7 15.2386 9.23858 13 12 13C14.7614 13 17 15.2386 17 18"`:

1. **Parsed Line Segments** (relevant arrow parts):
   | Element | Command | Start (X,Y) | End (X,Y) |
   |---------|---------|-------------|-----------|
   | Shaft | M12 10V3 | (12,10) | (12,3) |
   | Left barb | M12 3L9 6 | (12,3) | (9,6) |
   | Right barb | M12 3L15 6 | (12,3) | (15,6) |

2. **Convergence Point**: All three lines **start** at **(12,3)** (top-center, y=3 is higher on screen). This is the **arrowhead tip** – lines extend downward/outward from here .

3. **Roles & Direction**:
   - **Shaft**: (12,3) → (12,10) — travels **downward** (y=3 to y=10, lower on screen).
   - **Barbs**: Spread outward/down from (12,3) to (9,6) and (15,6).
   - **Arrow points toward convergence/head at (12,3)**: **UPWARD-pointing arrow** (shaft travels down from head, so direction is up/toward top) .

This matches **cloud upload** (up arrow on cloud base) or **temperature arrow up** (rising/high temp) patterns .
