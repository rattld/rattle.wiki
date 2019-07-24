In this article you will learn how to run the Rattle app on your phone in a development environment. Please make sure you have installed the Expo client on your mobile device:

* [Android](https://play.google.com/store/apps/details?id=host.exp.exponent&hl=en_US)
* [iOS](https://apps.apple.com/us/app/expo-client/id982107779)

Also, make sure you've [setup](https://github.com/rattld/rattle/blob/master/README.md#setup) the project.

***

### Let us...BEGIN!
When this wiki fails you, go [here](https://docs.expo.io/versions/latest/workflow/up-and-running/) for more info.

Once you have installed both the Expo client on your mobile device, and setup the project, open your terminal and navigate to your project. Now start the app with:

`npm start`

This step may take a while. Refer to the [package.json](https://github.com/rattld/rattle/blob/master/package.json) to see what scripts are available to you. The `start` script will run `expo start`.

![Expo start stdout](https://github.com/rattld/rattle/blob/master/assets/wiki/expo_start.png)

Once this step is complete you should have a new tab automatically open in your browser to a localhost address. This is the **Metro Bundler** provided by the expo-cli. This is a localhost HTTP server that compiles the react-native project using [Babel](https://babeljs.io/). In the bottom-left corner you will see a QR code with the following options above it: tunnel, LAN, and local. Select `tunnel`.

![Metro Bundler](https://github.com/rattld/rattle/blob/master/assets/wiki/metro_bundler.png)

### Android Users

Open the Expo client app you downloaded from the Google Play Store. Select the option to scan a QR code and point your camera at the Metro Bundler QR code. As soon as Expo reads the QR code you will notice both the Metro Bundler and your phone giving you messages "building JavaScript bundle" or "downloading JavaScript bundle" - this is good!

![Android building](https://github.com/rattld/rattle/blob/master/assets/wiki/android_building.png)

### iOS Users

Open your phone Camera app and point it at the Metro Bundler QR code. You should receive a push notification from Expo. When you press the notification you will notice both the Metro Bundler and your phone giving you messages "building JavaScript bundle" or "downloading JavaScript bundle" - this is good!

![iOS QR scan](https://github.com/rattld/rattle/blob/master/assets/wiki/ios_qrscan.png)
![iOS building](https://github.com/rattld/rattle/blob/master/assets/wiki/ios_building.png)

### Both Users

Give it a moment and the app should appear on your phone! Because we selected `tunnel` the app will have [hot reloading](https://docs.expo.io/versions/latest/workflow/development-mode/) to your phone, so you are also setup for development!


***


# Now celebrate!

And head over to [What the heck does it do?](https://github.com/rattld/rattle/wiki/What-the-heck-does-it-do%3F)