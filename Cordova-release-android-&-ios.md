

* `sudo  cordova build --release android`  
* `jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore i63.keystore /Users/debianmaster/i63/mainweb/delivery/platforms/android/ant-build/MainActivity-release-unsigned.apk i63 

* `/Users/debianmaster/Downloads/adt-bundle-mac-x86_64-20140702/sdk/build-tools/21.1.2/zipalign -v 4 /Users/debianmaster/i63/mainweb/delivery/platforms/android/ant-build/MainActivity-release-unsigned.apk TastyTiffins_1.2.apk`    

# To generate server api keys
https://developers.google.com/mobile/add