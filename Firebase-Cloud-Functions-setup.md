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

export GOOGLE_APPLICATION_CREDENTIALS="path/to/key.json"
# to set the environmental variable to this location on your local; be mindful of syntax in Linux, Windows, iOS

firebase emulators:start --only functions
```

Deploy functions to firebase with pre-set with Firebase config
```
firebase functions:config:set service_account.private_key=<insert private_key from Service Account>
firebase functions:config:set service_account.project_id=<insert project_id from Service Account>
firebase functions:config:set service_account.client_email=<insert client_email from Service Account>
firebase functions:config:set options.database_url=<insert databaseURL from Service Account>
firebase functions:config:set options.storage_bucket=<insert storageBucket>