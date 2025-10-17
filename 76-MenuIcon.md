A packet that was introduced in ~2012, which contains a link to an image, which will be displayed
inside the menu. Additionally, there is a link that the player will be redirected to when they click
on the image.

| Size |  Datatype  | Description |
|:----:|:----------:|:------------|
|      | [[String]] | Content     |

The content is sent in the following structure:

```
<image_url>|<outlink>
```

## Version Differences

This packet was first added in `b535`. It would not contain any data, and just indicate to the client that a title update has occurred.
The content itself was loaded over `/web/osu-title-image.php`, which returns the menu image. If the user clicks on the menu image, it will open `/web/osu-title-image.php?l=1` inside the browser, which would redirect you to the target url.
