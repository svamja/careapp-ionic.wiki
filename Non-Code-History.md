    ionic start careapp sidemenu

added "www/lib" to .gitignore

    bower install ngCordova


Followed steps given below:

[https://github.com/Wizcorp/phonegap-facebook-plugin/blob/master/platforms/browser/README.md](https://github.com/Wizcorp/phonegap-facebook-plugin/blob/master/platforms/browser/README.md)

    cordova platform add browser
    cordova -d plugin add https://github.com/Wizcorp/phonegap-facebook-plugin/ --variable APP_ID="[123456789]" --variable APP_NAME="CareApp"

Below are checked in to git

    cp plugins/com.phonegap.plugins.facebookconnect/platforms/browser/www/cordova*js www/
    cp -R plugins/com.phonegap.plugins.facebookconnect/platforms/browser/www/phonegap/ www/

Created FB App
Created Keyhash for Facebook App (Linux): 

    keytool -exportcert -alias androiddebugkey -keystore $HOME/.android/debug.keystore | openssl sha1 -binary | openssl base64
password: "android"


    TODO: Create a FB Test App for development

