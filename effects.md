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
You can configure the color of the damage entity display.

Both hex values and the colors listed below can be used.

color type : `#hex, black, gold, gray, blue, green, aqua, red, yellow, white`

![image](https://github.com/user-attachments/assets/842c1043-afe0-4fbc-a991-2f1927f07ca8)

## transformation
```
default_effect:
    ...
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

https://redmine.riddler.com.ar/projects/exp4j/wiki/Built_in_Functions

The exp4j library is used, and most of the usage details are provided in the link.

The parameter "t" represents the time tick that has passed since the damage was generated, while "r" refers to a random value between 0 and 1
