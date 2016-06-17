We use the [transifex](https://www.transifex.com/) client to get the latest translations.

**1. Install the transifex client with easy_install pip:**
```
$ sudo easy_install pip
$ sudo pip install transifex-client
```

**Or install the transifex client from pip repo:**
```
$ curl -O https://raw.github.com/pypa/pip/master/contrib/get-pip.py
$ python get-pip.py
$ sudo pip install transifex-client
```

**Or install the transifex client from source:**
```
$ git clone http://code.transifex.com/transifex-client
$ cd transifex-client
$ python setup.py install
```
**2. Change into the wheelmap project:**
```
$ cd wheelmap
```

Now you are ready to pull the latest translation files from transifex, but before you pull the translation files into the project, please check and config the file `.transifexrc` that should be located in your home folder. Learn more about it [here](http://docs.transifex.com/client/config/).

**3. To get the latest translation files, run:**
```
$ tx pull 

# don't worry about where to put the files, it will be done automatically
```

**4. Check for all rake tasks with:**
```
$ bundle exec rake -T
```

**5. Then run:**
```
$ bundle exec rake i18n:js:export 

# generates and exports translations to JS file(s) - no further precompiling needed
```

That's it!

**Important:**

Don't use `rake generate:i18n_js` anymore as this is legacy code that has to be removed in the future.

**For further documentation, learn how to get started here:**

- http://docs.transifex.com/api/
- http://docs.transifex.com/client/