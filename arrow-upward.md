# arrow upward

**Upward Arrow SVG (from temperature/cloud icon series):**

```svg
<svg width="120px" height="120px" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M12 3V13M12 3L15 6M12 3L9 6" stroke="#000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
</svg>
```

**Arrow direction analysis using the "Three-Line Convergence Point Analysis" method:**

### 1. Parse the SVG Path
The path `M12 3V13M12 3L15 6M12 3L9 6` contains **three line segments**:
- **Line 1 (Shaft)**: `M12 3V13` → Start (12,3) → End (12,13)
- **Line 2 (Right barb)**: `M12 3L15 6` → Start (12,3) → End (15,6)  
- **Line 3 (Left barb)**: `M12 3L9 6` → Start (12,3) → End (9,6)

### 2. Identify Convergence Point
**All three lines start at the exact same point (12,3)** → This is the **arrowhead (tip/convergence point)** .

### 3. Assign Roles and Analyze Direction
| Line Role  | Start Point | End Point | Direction from Head | Length  |
|------------|-------------|-----------|---------------------|---------|
| **Shaft**  | (12,3) → (12,13) | **Downward** (y:3→13) | Toward bottom of SVG | 10 units |
| **Right Barb** | (12,3) → (15,6) | **Down-right** (y:3→6) | Toward bottom-right | ~3.6 units |
| **Left Barb**  | (12,3) → (9,6)  | **Down-left** (y:3→6)  | Toward bottom-left  | ~3.6 units |

### 4. Determine Arrow Direction
- **Convergence/Head**: (12,3) - **top-center** of viewBox 
- **Shaft travels downward** from head (y=3→y=13, **increase in Y = downward on screen**) 
- **Arrow points toward the convergence point (head)** = **UPWARD** 

**Proof: This is the exact "reversed" pattern of your previous downward arrow.** 
- Previous: Head at **bottom** (12,21), shaft **up** → **downward arrow** 
- Current: Head at **top** (12,3), shaft **down** → **upward arrow** 

**Final Answer: The arrow points UPWARD (toward y=3, top of SVG)** - perfect match for **temperature rising**, **cloud upload**, **hot weather** icons .