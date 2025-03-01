# assets
Damage images are displayed in bitmap format, with each position fixed as [0 1 2 3 4 5 6 7 8 9].

The horizontal size of the image is fixed at 10 times the vertical size, and each character is allocated a vertical size.

***

![](https://i.imgur.com/0fM0pRb.png)

For example, in the case of the default image, the vertical size is 32px and the horizontal size is 320px, with one character assigned every 32px.

# images
```
default_image:
  file: "default.png"
  space: -2
```
In this case, default_image is the image ID, and space refers to the spacing between characters.

The file path is displayed starting from the assets folder, so please ensure that the images you create are placed in the assets folder.







