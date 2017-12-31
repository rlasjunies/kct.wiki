// produce a release build
`ionic cordova build --release --prod android`

// generate a key
`keytool -genkey -v -keystore kct.keystore -alias kct -keyalg RSA -keysize 2048 -validity 10000`

// sign the build
`jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore kct.keystore ../platforms/android/build/outputs/apk/release/android-release-unsigned.apk kct`

// then from google developper page, upload the apk ...

[ionic doc](https://ionicframework.com/docs/v1/guide/publishing.html)

