## ResourcePack
Since this plugin requires a resourcepack, let's configure the related settings first.

You can find the following content in the BetterDamage/config.yml file:
```
pack-path: BetterDamage/build
pack-type: zip # folder, zip
```
Currently, the resource pack is set to build.zip inside the BetterDamage folder.

You can change pack-type to folder if you prefer, but since I'm using Nexo, I'll only modify the pack-path.

```
pack-path: Nexo/pack/external_packs/BetterDamage
```

I won’t be providing alternative methods, so you’ll need to handle them on your own.

## Start
![](https://i.imgur.com/78XbQnx.png)

The structure of this plugin is very simple.

In this tutorial, we will follow this structure exactly as it is.

## assets
![](https://i.imgur.com/My4kCvN.png)

Damage images are displayed in bitmap format, with each position fixed as [0 1 2 3 4 5 6 7 8 9].

The horizontal size of the image is fixed at 10 times the vertical size, and each character is allocated a vertical size.

Creating images can be tedious, so let's download a pre-made example image instead.

![](https://i.imgur.com/Iq7MUWm.png)

Save the file as `img.png` and place it in the `BetterDamage/assets` folder.

![](https://i.imgur.com/Hcc87UC.png)

## images
Now, we need to register the created image.

Go to the BetterDamage/images folder and create a yml file with any name.

I'll name mine tuto_image.yml

![](https://i.imgur.com/wCLLPjr.png)


```
tuto_image:
  file: "img.png"
  space: 5
```
![](https://i.imgur.com/U6jbC5Y.png)

The file field should point to the path of the image we just created, and space controls the spacing between characters.

Negative values are also allowed.

## effects

