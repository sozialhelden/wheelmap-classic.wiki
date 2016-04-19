## How to generate a sprite for icons

Every time you call a website, your device (client) sends dozens or hundreds of http-requests to a server before loading a page. Because the servers are limited to handle a number of http-requests at the same time, it may slows down the page load. To reduce the page load we deliver the map-icons through a sprite.

### 1. Directories:

**The single icons are located in this directory:**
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

**It will publish the sprite on this path:**
```
/icons/icon-sprite.png (e.g. http://www.wheelmap.org/icons/icon-sprite.png)
```

### 2. How to:

**To generate the sprite, please run following command in the cli/shell:** 
```
$ script/png2sprite.sh public/icons-tmp | sort
```

Note: The folder `icons-tmp`is just an example (you can name it as you want)and will be removed automatically by the script after each newly generated sprite.

**To check, sort and count the output of your script, please run (without all files that have '@2x.png' in the file name):**
```
$ find public/icons -name "*$ext" -not -iname "*@2x$ext" -not -iname "icon-sprite.png" | sort | wc -l
```


