Problem: `zipalign not found`

Solution: `ln -s $ANDROID_HOME/build-tools/YOUR_SDK_VERSION/zipalign $ANDROID_HOME/tools/`

------------------

Problem: `$ANDROID_HOME not set`

Solution: `echo "export ANDROID_HOME=/path/to/android/sdk" >> ~/.bash_profile`

------------------

Problem: Fail to initialise 

Solution: uninstall the app, and run $rake