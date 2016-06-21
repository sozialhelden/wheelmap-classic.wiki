We use the [transifex](https://www.transifex.com/) client to get the latest translations. `Resources` are the files that are uploaded on transifex and need to be translated into other languages. Currently english is the source language, means all 21 languages of currently 22 available languages in our wheelmap app rely on `:en` files.

**1. First install pip:**

via easy_install:
```
$ sudo easy_install pip
```
or from source:
```
$ curl -O https://raw.github.com/pypa/pip/master/contrib/get-pip.py
$ python get-pip.py
```

or via Ubuntu packages:
```
sudo apt-get update
sudo apt-get install -y python-pip
python get-pip.py
```
**2. Then install the transifex client:**

via pip:
```
$ sudo pip install transifex-client
```
or from source:
```
$ git clone http://code.transifex.com/transifex-client
$ cd transifex-client
$ python setup.py install
```

**3. Change into the wheelmap project:**
```
$ cd wheelmap
```

Now you are ready to pull the latest translation files from transifex, but before you pull the translation files into the project, please check and config the file `.transifexrc` that should be located in your home folder. Learn more about it [here](http://docs.transifex.com/client/config/).

**4. To get the latest translation files, run:**
```
$ tx pull 

# don't worry about where to put the files, it will be done automatically

or:

$ tx pull -f

# use force pull when transifex skips to pull specific files 
```

**5. Check the status of the transifex resources files:**
```
$ tx status
```

**6. Then run:**
```
$ bundle exec rake i18n:js:export 

# generates and exports translations to JS file(s) - no further precompiling needed
```

**6. Check for all rake tasks with:**
```
$ bundle exec rake -T
```

That's it!

**Important:**

Don't use `rake generate:i18n_js` anymore as this is legacy code that has to be removed in the future.

**For further documentation, learn how to get started here:**

- http://docs.transifex.com/api/
- http://docs.transifex.com/client/