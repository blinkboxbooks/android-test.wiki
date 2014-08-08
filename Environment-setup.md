###Initial setup
--------------
Run the following shell commands to get the basic setup required

```
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"

brew doctor

```

``` 
brew install android-sdk
```
####Optional
```
brew install rbenv rbenv-gem-rehash ruby-build
rbenv install 2.1.2
rbenv global 2.1.2
rbenv rehash
```

###Android SDK Setup
-----------------
It is important to make sure that before installing and AVD's you have the intel system image.
![Example of android sdk](http://i.imgur.com/SG7N69s.png?1)

Also install HAXM support.

![HAXM support picture](http://i.imgur.com/nSlNPTh.png?1)

###Android AVD Setup
------------------
It is important to enable the host GPU and prefer an Intel processor.
In addition to this you may want to generate some SD card space to enable download of books in app.

![AVD setup](http://i.imgur.com/whk1MuT.png?1)