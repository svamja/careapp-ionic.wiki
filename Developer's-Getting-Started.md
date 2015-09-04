### ionic Setup

Clone

    git clone https://github.com/svamja/careapp-ionic

Bower Packages

    bower install

Node Modules

    npm install

Cordova Plugins

    cordova -d plugin add https://github.com/Wizcorp/phonegap-facebook-plugin/ --variable APP_ID="[Facebook Test App ID]" --variable APP_NAME="CareApp"
    cordova plugin add org.apache.cordova.network-information

Environment
    
    gulp setup-env --env dev

Key Hash for Android App

    keytool -exportcert -alias androiddebugkey -keystore $HOME/.android/debug.keystore | openssl sha1 -binary | openssl base64
    # password: "android"

Add Key hash to Facebook Test App (TODO: How)

### Laravel Setup

Clone

    git clone https://github.com/svamja/careapp-laravel

Plugins

    composer install

Create .env file

* see [[Non-Code-History#variables-added-in-env]]
* Add admin user and app user names, they will be created in next step

Run Setup Command

    php artisan app:setup





