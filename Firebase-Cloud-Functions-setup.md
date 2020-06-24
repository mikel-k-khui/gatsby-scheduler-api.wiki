Install dependency
```
npm install firebase-functions@latest firebase-admin@latest --save
npm install -g firebase-tools
```

Login to Firebase
```
firebase login # use your Firebase credential of the project
firebase use # to set the project currently available to your credential
```

Testing with [emulators](https://firebase.google.com/docs/functions/local-emulator)
```
firebase init emulators
# select Functions with arrow + space, press enter for all default settings

Get your a Service Accounts credential
# store this securely on your local

export GOOGLE_APPLICATION_CREDENTIALS=<insert your path>
# to set the environmental variable to this location on your local
# be mindful of syntax in Linux, Windows, iOS

firebase run serve
# allows you to create an integration testing when web app changed to send calls to an emulator

firebase run shell
# allows you to manually interact by CLI
```

Deploy functions to firebase with pre-set with Firebase config
```
export FIREBASE_CONFIG=<insert your path>

printenv (in Linux)
# to check environmental variables available at deployment time
```