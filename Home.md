Welcome to the leanplumMobile wiki!

Steps to run automated tests for:
## Android on Windows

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

## Either use physical device - connected with USB to your PC or use Emulator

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
1. Choose an android test suite from /suites folder
2. Modify included tests, if needed
3. Add more devices, if needed
4. Running tests on specific environment and application needs specific "Run configurations"

Example:
-Denvironment="api.leanplum.com" -Dapplication="Rondo QA Automation"
This will run tests on Rondo QA Automation app on Production environment

### Examples:
1/ This will run following test classes on one device
> something
`<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name="Mobile Tests" verbose="3" parallel="tests"
	thread-count="2">
	<test name="Google Pixel 2XL">
		<parameter name="id" value="Device one" />
		<classes>
			<class name="com.leanplum.tests.AppInboxTest" />
			<class name="com.leanplum.tests.InAppTemplateTest" />
			<class name="com.leanplum.tests.InAppTriggersTest" />
			<class name="com.leanplum.tests.InAppActionsTest" />
			<class name="com.leanplum.tests.PushNotificationTest" />
			<class name="com.leanplum.tests.AndroidPushNotificationTest" />
		</classes>
	</test>
</suite>`

2/ This will run different test classes on multiple devices

`<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name="Mobile Tests" verbose="3" parallel="tests"
	thread-count="2">
	<test name="Google Pixel 2XL">
		<parameter name="id" value="Google Pixel 2XL" />
		<classes>
			<class name="com.leanplum.tests.AppInboxTest" />
			<class name="com.leanplum.tests.InAppTemplateTest" />
			<class name="com.leanplum.tests.InAppTriggersTest" />
			<class name="com.leanplum.tests.InAppActionsTest" />
			<class name="com.leanplum.tests.PushNotificationTest" />
			<class name="com.leanplum.tests.AndroidPushNotificationTest" />
		</classes>
	</test>
	<test name="Samsung A5">
		<parameter name="id" value="Samsung A5" />
		<classes>
			<class name="com.leanplum.tests.InAppActionsTest" />
			<class name="com.leanplum.tests.AppInboxTest" />
		</classes>
	</test>
</suite>`

Important: Parameter "id" should be different for each test run in order to present the report correctly

### Reporting
After tests are done similar message will appear in the IDE:
For local report use command: allure serve allure-results_YYYY_MM_DD_HH_MM_SS_MS

To generate Allure report, go to folder /target and run 'allure serve allure-results_YYYY_MM_DD_HH_MM_SS_MS' in command prompt.

Example:
![](https://i.imgur.com/VDaHv38.png)


Steps to run automated tests for:
## iOS on MAC

### Java
1. Java - install Java SDK 8.0 and above
2. Environment setup for MAC - [Guide](https://docs.oracle.com/javase/10/install/installation-jdk-and-jre-macos.htm)

### Install Homebrew
https://brew.sh/
Run `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` in the terminal

### Install node js and npm
Run `brew install node` in terminal


### Appium - desktop client - above v1.15 - can be used for debugging and manual tasks
1. [Download](https://github.com/appium/appium-desktop/releases/tag/v1.13.0) and install Appium desktop client - [guide](http://www.automationtestinghub.com/appium-desktop)

### XCode - above v11
1. Download from App Store

### XCode command lines
1. In terminal `xcode-select --install`

### Add account in XCode
1. Go to Xcode -> preferences -> account
2. Add Apple ID

### Carthage
1. Install Carthage -> `brew install Carthage` in terminal

### Initialize WebDriverAgent project
1. Navigate to /Applications/Appium.app/Contents/Resources/app/node_modules/appium/node_modules/appium-webdriveragent via terminal
2. Run `mkdir -p Resources/WebDriverAgent.bundle`, then `./Scripts/bootstrap.sh -d`

### Open WebDriverAgent.xcodeproj in Xcode
1. Navigate to /Applications/Appium.app/Contents/Resources/app/node_modules/appium/node_modules/appium-webdriveragent via Finder and open WebDriverAgent.xcodeproj in Xcode

### Connect physical device to the MAC
1. Connect a physical device to the MAC
2. It should be visible in XCode
![](https://i.imgur.com/43wpd9T.png)
3. Try Clean - Build - Run the IntegrationApp from XCode and it should run the IntegrationApp on the device
![](https://i.imgur.com/J4IWFGN.png)
4. This should run the IntegrationApp from the WebDriverAgent.xcodeproj - if IntegrationApp is not able to run, issues must be resolved before trying to run Rondo-iOS automation

### Setup WebDriverAgentLib and WebDriverAgentRunner
1. For WebDriverAgentLib and WebDriverAgentRunner targets, go to general tab and select "Automatically manage signing", and then select your Development Team
2. Clean - Build - Run for _**both **_projects
![](https://i.imgur.com/czEyJM0.png)

### Check device UDID
1. Run `xcrun instruments -s devices` in terminal - get the UDID of the physical device
![](https://i.imgur.com/bYihqSz.png)

### Setup properties file
1. Find ios_phones.properties file in java Mobile Automation project
2. Replace the UDID your device
![](https://i.imgur.com/wushkfe.png) 
3. Change platformVersion to the corresponding device version
4. Change deviceName to the corresponding device name

### Rondo-iOS
1. Make sure Rondo-iOS is installed on the device

## Run tests
Choose a test to run from src/test/java/com/leanplum/tests
