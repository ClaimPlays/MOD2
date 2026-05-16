---=====================================================---
--- Implementation Guide for PickSystem Integration    ---
---=====================================================---

## Installation Instructions

### 1. Add to Main MOD File

In your main MOD initialization file:

```lua
local PickSystemManager = require("src/PickSystemManager")

function init()
    -- Initialize PickSystem
    g_pickSystemManager = PickSystemManager:new()
    
    -- Other initialization...
end
```

### 2. Main Update Loop

Add to your main update function:

```lua
function update(deltaTime)
    local camera = getCamera()  -- Your camera reference
    local screenSize = {g_screenWidth, g_screenHeight}
    
    -- Update pick system
    if g_pickSystemManager then
        g_pickSystemManager:update(camera, screenSize, deltaTime)
    end
    
    -- Other update logic...
end
```

### 3. Input Handling

```lua
function onInputEvent(inputAction, inputValue)
    if inputAction == "PICK_OBJECT" and inputValue > 0 then
        -- F Key pressed
        g_pickSystemManager:handlePickInput(getCamera())
    
    elseif inputAction == "NEXT_OBJECT" and inputValue > 0 then
        -- N Key
        g_pickSystemManager:selectNextNearby()
    
    elseif inputAction == "PREV_OBJECT" and inputValue > 0 then
        -- B Key
        g_pickSystemManager:selectPreviousNearby()
    
    elseif inputAction == "MOVE_OBJECT" and inputValue ~= 0 then
        -- T/R Keys
        local selectedObject = g_pickSystemManager:getSelectedObject()
        if selectedObject then
            -- Implement movement based on active axis
            -- See next section
        end
    
    elseif inputAction == "ROTATE_OBJECT" and inputValue ~= 0 then
        -- Q/E Keys
        local selectedObject = g_pickSystemManager:getSelectedObject()
        if selectedObject then
            -- Implement rotation based on active axis
        end
    
    elseif inputAction == "CYCLE_AXIS" and inputValue ~= 0 then
        -- Cycle through X, Y, Z axes
        local currentAxis = g_pickSystemManager.activeAxis
        local nextAxis
        
        if currentAxis == "X" then nextAxis = "Y"
        elseif currentAxis == "Y" then nextAxis = "Z"
        else nextAxis = "X" end
        
        g_pickSystemManager:setActiveAxis(nextAxis)
    end
end
```

---=====================================================---
--- FEATURE BREAKDOWN                                  ---
---=====================================================---

## A) Raycast Pick System

**How it works:**
1. When F is pressed, raycast originates from camera center
2. Raycast travels forward in camera viewing direction
3. Hits first valid construction object
4. Traverses UP to find proper root parent node
5. Returns root construction object

**Key advantages:**
- ✓ Consistent object selection
- ✓ Works with complex child structures
- ✓ No false positives from tiny mesh nodes
- ✓ Efficient filtering

**Validation checks:**
- Filters out Physics/Trigger/Light nodes
- Checks node size (ignores tiny nodes)
- Validates entity existence (entityExists())
- Proper parent traversal


## B) Nearby Cache System

**How it works:**
1. Camera position tracked
2. All valid construction objects within 100m cached
3. Cache updates every 0.5 seconds
4. Objects sorted by distance

**Performance benefits:**
- ✗ NOT scanning entire scene on every F press
- ✓ Only checking objects in visible radius
- ✓ Reusing cache between frames
- ✓ Minimal CPU impact

**Cache contains:**
- Object node reference
- Distance from camera
- Easy access for list display


## C) Improved UI/HUD

**Layout:**
```
┌─────────────────────────────┐
│ 🔧 OBJECT EDITOR            │ <- Header with title
├─────────────────────────────┤
│ 📦 ObjectName               │
│ Pos: X123.4  Y456.7  Z789.1 │ <- Coordinates
│ Rot: X45.0°  Y90.0°  Z0.0°  │ <- Rotation
│ Axis: Y ●                   │ <- Active axis (color coded)
│ Snap: ON ✓                  │ <- Snap status
├─────────────────────────────┤
│ [F] Pick Object             │
│ [N/B] List Objects          │ <- Compact help
│ [T/R] Move  [Q/E] Rotate    │
└─────────────────────────────┘

┌──────────────────┐
│ NEARBY OBJECTS   │
├──────────────────┤
│ ► ObjectA (2m)   │ <- Current selection (green)
│ ● ObjectB (5m)   │ <- Hovered (yellow)
│  ObjectC (12m)   │
│  ObjectD (25m)   │
│  ObjectE (45m)   │ <- Max 5 items shown
└──────────────────┘
```

**Features:**
- ✓ Compact: Takes minimal screen space
- ✓ Modern: Semi-transparent panels, clean borders
- ✓ Informative: All critical info visible
- ✓ Visual: Color coding for axes and status
- ✓ Clear separation: Info → Controls → List


## D) Enhanced Parent Traversal

**Problem solved:**
Construction objects often have complex child structures:
- Root Object
  - Mesh Node
  - Trigger Node
  - Physics Compound
  - Transform Node
    - Actual geometry

**Solution:**
1. Raycast hits ANY of these nodes
2. System traverses UP parent chain
3. Identifies proper construction root
4. Skips intermediate transform nodes

**Algorithm:**
```
Current = RaycastHitNode
Loop until root found or limit reached:
  - If this is valid construction node
    - Check if it's the actual root
    - If yes, return it
  - Move to parent
  - If no parent, stop
```


---=====================================================---
--- CONFIGURATION TUNING                              ---
---=====================================================---

### Pick System Config (PickSystem_Enhanced.lua)

```lua
NEARBY_DISTANCE = 100       -- Change cache radius
RAYCAST_MAX_DISTANCE = 500  -- How far raycast travels
CACHE_UPDATE_INTERVAL = 0.5 -- Cache refresh rate
MIN_NODE_SIZE = 0.1         -- Ignore tiny nodes
```

### HUD Config (HUDSystem_Compact.lua)

```lua
width = 350                 -- Panel width in pixels
maxListItems = 5            -- Max objects in nearby list
posX, posY = 0.02, 0.02     -- Screen position (0-1)
```

### Colors

Red/Green/Blue axis:
```lua
X axis: {1, 0.3, 0.3, 1}    -- Red
Y axis: {0.3, 1, 0.3, 1}    -- Green
Z axis: {0.3, 0.3, 1, 1}    -- Blue
```


---=====================================================---
--- TROUBLESHOOTING                                   ---
---=====================================================---

### Issue: F Pick doesn't select object

**Check:**
1. Raycast hits something? 
   - Add debug print in raycastFromCamera()
2. Parent traversal working?
   - Print findConstructionRoot() result
3. Is object valid?
   - Check entityExists() returns true

**Debug code:**
```lua
local rayResult = pickSystem:raycastFromCamera(camera)
if rayResult then
    print("Raycast hit: " .. getName(rayResult.node))
    local root = pickSystem:findConstructionRoot(rayResult.node)
    print("Root found: " .. (root and getName(root) or "NONE"))
else
    print("Raycast returned nothing!")
end
```

### Issue: Wrong object selected

**Likely causes:**
1. Parent traversal stopped too early
   - Increase maxIterations in findConstructionRoot()
2. Raycast hitting child node, not root
   - Check IGNORE_NODE_TYPES list
3. Node size filter blocking valid objects
   - Lower MIN_NODE_SIZE threshold

### Issue: Performance issues

**Optimizations:**
1. Reduce NEARBY_DISTANCE (e.g., 50m instead of 100m)
2. Increase CACHE_UPDATE_INTERVAL (e.g., 1.0s instead of 0.5s)
3. Reduce RAYCAST_MAX_DISTANCE if objects are closer
4. Limit maxListItems in HUD


---=====================================================---
--- NEXT STEPS                                        ---
---=====================================================---

1. Extract modified files from MOD2 repo
2. Place in your FS25 MOD folder
3. Update main MOD init file with integration code
4. Test with "F" key to pick objects
5. Use N/B to navigate nearby list
6. Fine-tune configuration based on testing

**Expected result:**
- Reliable object picking
- Smooth hover highlighting
- Clean, modern UI
- Good performance

---
