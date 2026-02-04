# Configuration

## Animation : 

#### You can add your own animation if you dont like mine 🥹

```lua
Config.Animation = {
    LEGSUP = {
        DICTJUMP = "lifted@animation",
        ANIMJUMP = "lifted_clip",

        DICTIDLE = "luidle@animation",
        ANIMIDLE = "luidle_clip",

        DICTLIFT = "liftanima@animation",
        ANIMLIFT = "liftanima_clip"

    },
    PULLUP = {

        DICTJUMP = "pupanim@animation",
        ANIMJUMP = "pupanim_clip",

        DICTIDLE = "puidle@animation",
        ANIMIDLE = "puidle_clip",

        DICTLIFT = "pulift@animation",
        ANIMLIFT = "pulift_clip"

    }
}

```

## Keys configuration :
#### Change the keys here

```lua
Config.Keys = {
    INTERACT = 38, -- E
    LEGSUP_SUPPORT = 113, -- G
    PULLUP_SUPPORT = 246,  -- Y
    TOGGLE_SUPPORT = 73 -- X
}
```

## Distances :
#### Setup Distances here

```lua
Config.Distances = {
    LEGSUP_MAX = 1.5,
    PULLUP_MIN = 3.0,
    PULLUP_MAX = 5.0,
    MIN_WALL_DISTANCE = 1.5,
    MIN_ROOF_HEIGHT = 3.0
}
```

## Cooldown time for toggling support position :
#### Raise or lower the cooldown between each time a try to be in support mode

```lua
Config.SupportToggleCooldown = 5000
```

## Arc parameters for the legsup interaction :

```lua
Config.Arc = {
    ARC_UP_FORCE = 4.2, -- Initial upward force
    ARC_FORWARD_FORCE = 4.2, -- Forward force applied at each step
    ARC_STEP_TIME = 40, -- Time (in ms) between each arc step
    ARC_STEPS = 6 -- How many time do we applied ARC_FORWARD_FORCE and ARC_UP_FORCE
}
```


## Pulling parameters for the pullup interaction :
#### Setup the pulling duration

```lua
Config.Pulling = {
    PULLING_DURATION = 1200,
    PULLING_HEIGHT = 5.0
}
```

## Offsets for positioning the player during interactions you can see this in AlignPlayer function :
#### if your custom animation isn't straight you can adjust here

```lua
Config.OffsetPullup = {
    FRONT_OFFSET = 1.5,   
    SIDE_OFFSET  = 0.0, 
    Z_OFFSET     = 0.0 
}
```

```lua
Config.OffsetLegsup = {
    SUPPORT_OFFSET = 0.80,   
    HEIGHT_OFFSET  = 0.0
}
```

## Set to true to enable debug commands like /legsup , /pullup and /aforce :

```lua
Config.debug = false
```
## Set to true to disable the interaction buttons and use only Alt+Click interactions ox_target or ContextMenu :

```lua
Config.DisableInteractionButtons = true
```

## I will change this in futur update :

```lua
Config.EnableOxIntegration = nil  
Config.EnableContextMenuIntegration = nil
```