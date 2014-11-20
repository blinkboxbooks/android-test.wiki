### Find good Calabash tutorial

The best tutorial / cookbook we know is located at [xamarin developer portal](http://developer.xamarin.com/guides/testcloud/calabash/introduction-to-calabash/)

Google groups for [calabash-android](https://groups.google.com/forum/#!topic/calabash-android) and [calabash-ios](https://groups.google.com/forum/#!searchin/calabash-ios) is a good entry point into the calabash open source community. You can join, look for questions and topics, or ask your own question.

**Other resources:**
* [Ruby API](http://ruby-doc.org/core-2.1.0)
* [Cucumber](https://github.com/cucumber/cucumber/wiki/A-Table-Of-Content)

### Run calabash-android tests in RubyMine

See [this answered at Stackoverflow](http://stackoverflow.com/questions/19392164/running-calabash-android-from-rubymine)

### Try out a page object, or explore AUT UI

A great way to play with and debug Page objects is by using calabash-console, an irb with pre-loaded calabash code. We extended it with a custom [irbrc file](https://git.mobcastdev.com/TEST/android-test/blob/master/irbrc) so that it also loads our support modules and page models. You can enter the console mode by running [calabash:console](https://git.mobcastdev.com/TEST/android-test/blob/master/Rakefile#L136) rake task

```
$ rake calabash:console
Starting calabash-android console...
Loading /Users/aliaksandr/dev/test/android-test/irbrc
Running irb...
Loading blinkbox Books support code...

irb(main):001:0> include PageObjectModel
Object < BasicObject

irb(main):002:0> anonymous_library_page.displayed?
true

irb(main):003:0> anonymous_library_page.open_
anonymous_library_page.open_drawer_menu      anonymous_library_page.open_first_book       anonymous_library_page.open_menu_and_signin  anonymous_library_page.open_timeout
anonymous_library_page.open_entry            anonymous_library_page.open_menu             anonymous_library_page.open_option_button    anonymous_library_page.open_timeout=

irb(main):003:0> anonymous_library_page.open_menu
D, [2014-10-12T22:42:00.868439 #12083] DEBUG -- : Delegating method call #tap_when_element_exists({:timeout=>5}) for selector "* id:'togglebutton_home'" to calabash
```

### Explorer AUT UI with a visual inspector

The best inspector [we have found](http://jira.blinkbox.local/confluence/display/TEST/Automation+UI+Inspector+appraisals) is Appium UI inspector. Although we're not using appium for automation, we can install it locally and use its UI inspector to explore our android and ios apps.

See [appium.io](http://appium.io) for more details.

[[ https://monosnap.com/image/qlnj7gPd0T7WoVLf7Fa8FbQgSvFEKP.png | height = 500px ]]

![Step 2](https://monosnap.com/image/m7F2QPRzGjU5kQ9AwoMjxrRvW9vFkZ.png)

![Step 3](https://monosnap.com/image/7m6awaZvsVbjHCwmECq3J0WVyOEOve.png)