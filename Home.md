Welcome to the leanplumMobile wiki!

Steps to run automated tests for:
## Android

### Java
1. Java - install Java SDK 8.0 and above
2. Setup environmental variables - [guide](http://www.automationtestinghub.com/setup-java-environment-variables/)

### Android studio
1. [Download](https://developer.android.com/studio) and install Android Studio - will be used to run emulator of devices. In case of issues please follow [this](http://www.automationtestinghub.com/download-and-install-android/).
2. Install Android SDK tools - follow this [guide](http://www.automationtestinghub.com/install-additional-android-sdk-tools/)
3. Setup environmental variables - [guide](http://www.automationtestinghub.com/setup-android-environment-variables/)

### Appium service
1. Check, if node.js is installed on your system: `node --version` and `npm --version`
If they're installed skip following:
* [Download node.js windows installer](https://nodejs.org/en/download/)
* Install install node.js & npm - most likely it'll be Next-Next-Finish setup
* Verify installation in new cmd prompt: `node --version`, `npm --version`, `where node`, `where npm`
2. Install appium with npm: `npm install -g appium`
3. Verify appium is installed: `appium -v` and `where appium`

### Appium - desktop client - can be used for debugging and manual tasks - good to have
1. [Download](https://github.com/appium/appium-desktop/releases/tag/v1.13.0) and install Appium desktop client - [guide](http://www.automationtestinghub.com/appium-desktop)

### Emulator preparation
1. Add virtual devices from Android Studio, follow steps on screenshot
![](https://i.imgur.com/dX7Z6aZ.png)

2. Download system image - in this case device is Pixel 2XL, system image is Android v9 Pie
![](https://i.imgur.com/cDkus07.png)

3. Start the emulator and wait for it to load
![](https://i.imgur.com/i5l4S0l.png)

4. Install Rondo app on the emulator - drag and drop apk file from resources folder on to the emulator window
![](https://i.imgur.com/uFsyYgV.png)

## Run tests
Choose a test to run, then as a run configuration add - -Dos=android -DdeviceType=emulator