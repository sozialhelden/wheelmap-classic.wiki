## How to generate a sprite for icons

### 1. Directories:

**To reduce the page load we deliver the map-icons through a sprite. The single icons are located in this directory:**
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

**To generate the sprite, please run following command in the cli/shell:** 
```
$ script/png2sprite.sh public/icons-tmp | sort
```

Note: The folder `icons-tmp`is just an example and will be automatically removed by the script after the new sprite has been generated.

**To check, sort and count the output of your script, please run (without all files that have '@2x.png' in the file name):**
```
$ find public/icons -name "*$ext" -not -iname "*@2x$ext" -not -iname "icon-sprite.png" | sort | wc -l
```


