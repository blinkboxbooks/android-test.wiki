###Ruby setup
------------------
Having installed ruby you may find that you need to install a few basic programs to get off the ground.

```
gem install bundler
bundle install
```

####_Optional_

On OS-X gems will default to being saved in root owned location.
It is possible to create a custom gem location and point ruby gems to use that.

```
bundle install gem_name --path /custom location
```
Or you can set all gems to a particular directory
```
mkdir -p ~/.gems
export GEM_HOME="$HOME/.gems"
export GEM_PATH="$GEM_HOME:/var/lib/ruby/gems/1.8"
```

###Brew setup
--------------
Run the following shell commands to get the basic setup required

```
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"

brew doctor

```

``` 
brew install android-sdk
```
####_Optional_
```
brew install rbenv rbenv-gem-rehash ruby-build
rbenv install 2.1.2
rbenv global 2.1.2
rbenv rehash
```

###Android SDK Setup
-----------------

Notice: Brew will have set your `$ANDROID_HOME` path so you don't need to worry about it.

It is important to make sure that before installing and AVD's you have the intel system image.
![Example of android sdk](http://i.imgur.com/SG7N69s.png?1)

Also install HAXM support.

![HAXM support picture](http://i.imgur.com/nSlNPTh.png?1)

###Android AVD Setup
------------------

Note: [Genymotion](http://www.genymotion.com) is an alternative to the native emulator.

Find AVD's available here..

![AVD location](http://i.imgur.com/03qqYCh.png?1)

It is important to enable the host GPU and prefer an Intel processor.
In addition to this you may want to generate some SD card space to enable download of books in app.

![AVD setup](http://i.imgur.com/whk1MuT.png?1)


###Android Keystore
------------------

For avd's to install APK's that have been created by developers in debug mode or release you will need to sign them.

To do this; generate a keystore.

```
keytool -genkey -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
```

###Summary generic calabash-android set up
------------------
A good generic set up steps needed for android-calabash to work with your apk can be found here: 
[environment-setup-for-calabash-testing](http://gregeng.github.io/blog/2014/03/10/environment-setup-for-calabash-testing/)

###Additional setup
-------------------

Please find the [README](https://git.mobcastdev.com/TEST/android-test/blob/master/README.md) available that covers basic project usage.

For additional commands run `rake -T` in the project directory.
