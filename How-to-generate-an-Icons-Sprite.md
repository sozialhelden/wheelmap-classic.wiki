## Generate Sprite

### 1. Directories:

**To reduce page load we deliver the map-icons through a sprite. The single icons are located in this directory:**
```
public/icons/
```

**You can find the script which generates the sprite here:**
```
script/png2sprite.sh
```
**To see the latest result, please look here:**
```
public/icons/icon-sprite.png
```

**It will publish the sprite on this path on the server:**
  ```
  /icons/icon-sprite.png (e.g. http://www.wheelmap.org/icons/icon-sprite.png)
  ```

### 2. How to:

**After you have made your changes, you can also manually generate the sprite from the root via the cli/shell:**
  ```
  $ find public/icons -name "*$ext" -not -iname "*@2x$ext" -not -iname "icon-sprite.png" | sort
  ```

**If you also want to check how many icons have been generated for the sprite, please run:**
  ```
  $ find public/icons -name "*$ext" -not -iname "*@2x$ext" -not -iname "icon-sprite.png" | sort | wc -l
  ```
**If you want to generate the sprite through the script, then please run:** 
```
$ script/png2sprite.sh public/icons-tmp
```

Note: The folder `icons-tmp`is just an example and will be automatically removed by the script after the new sprite has been generated.
