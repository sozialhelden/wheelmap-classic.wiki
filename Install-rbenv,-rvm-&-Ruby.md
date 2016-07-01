Additionally to the `README.md` we have listed here a few more infos about how to install **rbenv**, **rvm** and **ruby** in different environments, at the moment they are: `MacOS`and `Ubuntu 12.04`.

## Index

- rbenv
- rvm
- ruby 2.2.2


## Install rbenv

MacOS

```
$ brew install rbenv ruby-build
$ rbenv install 2.2.2
$ echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.bash_profile
$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
```

Ubuntu 

```
$ cd ~
$ git clone git://github.com/sstephenson/rbenv.git .rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile

$ git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
$ echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bash_profile
$ source ~/.bash_profile
```

Learn more about **rbenv** [here](https://github.com/rbenv/rbenv).

## Install rvm

MacOS / Ubuntu

```
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
$ \curl -sSL https://get.rvm.io | bash -s stable --ruby
$ source ~/.rvm/scripts/rvm
```

Learn more about **rvm** [here](https://rvm.io/rvm/install).

## Install Ruby 2.2.2

MacOS / Ubuntu

via rbenv:
```
$ rbenv global 2.2.2
$ rbenv rehash
```

via rvm:
```
$ rvm install 2.2.2
$ rvm use 2.2.2 
```