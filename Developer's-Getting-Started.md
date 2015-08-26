### ionic Setup

Clone

    git clone https://github.com/svamja/careapp-ionic

Bower Packages

    bower install

Cordova Plugins

    cordova -d plugin add https://github.com/Wizcorp/phonegap-facebook-plugin/ --variable APP_ID="[Facebook Test App ID]" --variable APP_NAME="CareApp"
    cordova plugin add org.apache.cordova.network-information

Key Hash for Android App

    keytool -exportcert -alias androiddebugkey -keystore $HOME/.android/debug.keystore | openssl sha1 -binary | openssl base64
    # password: "android"

Add Key hash to Facebook Test App (TODO: How)

Refer to commands given on [[Non Code History]] page too, if you run into issues.

### Laravel Setup

Clone

    git clone https://github.com/svamja/careapp-laravel

Plugins

    composer install

Environment File .env
* see [[Non-Code-History#variables-added-in-env]]
* Add admin user and app user names, they will be created in next step
* run app:setup command to create empty databases and admin and app users

    php artisan app:setup





