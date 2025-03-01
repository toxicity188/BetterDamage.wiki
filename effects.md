```
default_effect:
    image: default_image #default_image.yml
    duration: 20
    interval: 2 #Interpolation duration
    color: "#FFD800" #Color override
    transformation: #Transformation
        position:
            x: 0 #X-axis (left-right)
            y: 1.5sin(t / 40 * pi) #Y-axis (up-down)
            z: 0 #Z-axis (forward-backward)
        rotation:
            x: 60(r - 0.5)
            z: 0
            y: 60(r - 0.5)
        scale: #1 to 0
            x: cos(t / 40 * pi)
            y: cos(t / 40 * pi)
            z: cos(t / 40 * pi)
```

## image
```
default_effect:
    image: default_image
    ...
```
The image ID set in [HERE](https://github.com/toxicity188/BetterDamage/wiki/images#images) is assigned to configure which image to display.

## duration
```
default_effect:
    duration: 20
    ...
```
The duration for which the damage is displayed. (Unit: tick)

## interval
```
default_effect:
    interval: 2
    ...
```
This is the time at which the damage position is updated. (Unit: tick)

The minimum value is 1, and higher values may cause unnatural behavior but can save packets.

## color
```
default_effect:
    color: "#FFD800"
    ...
```
[](https://camo.githubusercontent.com/2c05eec355cef02e04a1acc8f851ce234388d1096a197e179a1f49bb70e00766/68747470733a2f2f692e696d6775722e636f6d2f534546533558412e706e67)